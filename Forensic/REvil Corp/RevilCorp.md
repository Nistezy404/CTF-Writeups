# Writeup — RevilCorp (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [RevilCorp](https://tryhackme.com/room/revilcorp) |
| **Categoria** | DFIR / Memory Forensics / Ransomware Analysis |
| **Ferramenta principal** | FireEye **Redline®** (análise de sessão de memória `.mans`) + VirusTotal |
| **Host comprometido** | `WIN-HKKQB6M7FTQ` |
| **Ransomware identificado** | REvil / Sodinokibi |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | 02/08/2021 (timestamps da sessão de memória) |

---

## 1. Contexto do incidente

A empresa fictícia foi vítima de um ataque de ransomware. A investigação é conduzida inteiramente a partir de uma **sessão de memória do Redline** (`AnalysisSession1.mans`), capturada do host comprometido `WIN-HKKQB6M7FTQ`. A partir dessa imagem de memória/triagem, foi possível reconstruir toda a cadeia do ataque: desde o download de um instalador falso do WinRAR, passando pela execução do ransomware **REvil (Sodinokibi)**, até a tentativa frustrada do usuário de decifrar seus próprios arquivos com uma ferramenta de "decryptor" falsa encontrada na internet.

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| FireEye Redline® | Análise da sessão de memória (`.mans`) — System Information, File System, Browser URL History, File Download History, Timeline |
| VirusTotal | Verificação de reputação do arquivo do "decryptor" baixado pela vítima |

---

## 3. Respostas das perguntas

### Pergunta 1 — Nome completo do funcionário comprometido

A aba **System Information** do Redline mostra, na seção *User Information*, o usuário logado no host no momento da coleta:

![Redline - System Information, usuário logado](./images/Compromissed_Employer_Name.png)

```
Domain:         WORKGROUP
Logged in User: John Coleman
Logged on User: WIN-HKKQB6M7FTQ\John Coleman,WORKGROUP\WIN-HKKQB6M7FTQ$
```

> **Resposta:** `John Coleman`

---

### Pergunta 2 — Sistema operacional do host comprometido

Ainda na aba **System Information**, a seção *Operating System Information* identifica o SO da máquina:

![Redline - System Information, sistema operacional](./images/Operation_System.png)

```
Operating System:        Windows 7 Home Premium 7601 Service Pack 1
Product Name:            Windows 7 Home Premium
Patch Level:              Service Pack 1
OS Build:                 7601
Operating System Bitness: 32-bit
```

> **Resposta:** `Windows 7 Home Premium 7601 Service Pack 1`

---

### Pergunta 3 — Nome do executável malicioso que o usuário abriu

No **File System**, filtrando a pasta `C:\Users\John Coleman\Downloads`, é possível ver que o usuário baixou e executou um arquivo disfarçado de instalador do WinRAR:

![Redline - Listagem da pasta Downloads com o WinRAR2021.exe](./images/Malicious_Package_Executable.png)

```
Full Path:  C:\Users\John Coleman\Downloads\WinRAR2021.exe
File Name:  WinRAR2021.exe
Size:       164 Kilobytes
```

> **Resposta:** `WinRAR2021.exe`

---

### Pergunta 4 — URL completa usada para baixar o binário malicioso

A aba **File Download History** registra exatamente de onde o arquivo foi baixado:

![Redline - File Download History, URL de origem do WinRAR2021.exe](./images/URL_Download_Malware.png)

```
Download Type:   Auto
Source URL:      http://192.168.75.129:4748/Documents/WinRAR2021.exe
Target Directory: C:\Users\John Coleman\Downloads\WinRAR2021.exe
File Size:        164 Kilobytes
```

> **Resposta:** `http://192.168.75.129:4748/Documents/WinRAR2021.exe`

---

### Pergunta 5 — Hash MD5 do binário

Na listagem detalhada de arquivos da pasta `Downloads` (coluna de hashes), correlacionando pelo timestamp `Changed: 2021-08-02 19:45:24Z` do `WinRAR2021.exe`:

![Redline - Listagem com hashes MD5 dos arquivos em Downloads](./images/MD5_of_Malware.png)

```
Changed:    2021-08-02 19:45:24Z
Attributes: Archive
Username:   WIN-HKKQB6M7FTQ\John Coleman
MD5:        890a58f200dfff23165df9e1b088e58f
```

> **Resposta:** `890a58f200dfff23165df9e1b088e58f`

---

### Pergunta 6 — Tamanho do binário em kilobytes

Confirmado tanto na listagem de Downloads quanto no histórico de download, o tamanho do arquivo `WinRAR2021.exe`:

![Redline - Tamanho do arquivo WinRAR2021.exe](./images/Binary_Size_in_Kilobytes.png)

```
File Name: WinRAR2021.exe
Size:      164 Kilobytes
```

> **Resposta:** `164 KB`

---

### Pergunta 7 — Extensão para a qual os arquivos do usuário foram renomeados

Após a execução do `WinRAR2021.exe` (dropper do REvil/Sodinokibi), o ransomware criptografou os arquivos do usuário e os renomeou acrescentando uma extensão aleatória gerada para esta infecção específica. Essa extensão aparece de forma consistente em diversos arquivos (ex.: `passwords.txt.t48s39la`, `sdl-redline.zip.t48s39la`, `CreditCardInfo.txt.t48s39la`) na pasta `Desktop\Finance`:

![Redline - Pasta Desktop com arquivos renomeados com a extensão .t48s39la](./images/Rename_Extansion.png)

```
C:\Users\John Coleman\Desktop\Finance\CreditCardInfo.txt.t48s39la
C:\Users\John Coleman\Desktop\passwords.txt.t48s39la
C:\Users\John Coleman\Desktop\sdl-redline.zip.t48s39la
```

> **Resposta:** `.t48s39la`

---

### Pergunta 8 — Quantidade de arquivos renomeados/alterados para essa extensão

Buscando pela string `.t48s39la` na **Timeline** do Redline (campos *Modified*/*Changed*), o Redline retorna o total de ocorrências dessa extensão em todo o sistema de arquivos:

![Redline - Timeline, busca por .t48s39la retornando 48 matches](./images/Number_of_Files_if_Extension_Modified.png)

```
Busca: .t48s39la
Resultado: 48 matches found
```

> **Resposta:** `48 arquivos`

---

### Pergunta 9 — Caminho completo do papel de parede alterado pelo atacante

É comportamento característico do REvil/Sodinokibi substituir o papel de parede da vítima por uma imagem de aviso de resgate, normalmente gravada em um arquivo `.bmp` temporário. Buscando pela extensão `.bmp` na **Timeline**, entre as 176 ocorrências encontradas, destaca-se o arquivo criado no diretório temporário do usuário, imediatamente após a onda de criptografia (mesma janela de horário `19:46:xx` dos demais artefatos do ataque):

![Redline - Timeline, busca por .bmp mostrando o arquivo do papel de parede em AppData\Local\Temp](./images/Wallpaper_Full_Path.png)

```
Timestamp: 2021-08-02 19:46:21Z
Field:     File/Modified
Path:      C:\Users\John Coleman\AppData\Local\Temp\<nome_gerado_pelo_ransomware>.bmp
```

> **Resposta:** `C:\Users\John Coleman\AppData\Local\Temp\<arquivo>.bmp`
>
> *Observação de evidência:* no print capturado, o nome exato do arquivo `.bmp` fica parcialmente coberto pelo cursor do mouse na coluna **Summary** da Timeline. O caminho da pasta está 100% confirmado (`C:\Users\John Coleman\AppData\Local\Temp\`) e a extensão também (`.bmp`), consistente com o comportamento documentado do REvil/Sodinokibi de gravar a imagem de resgate em um arquivo temporário com nome aleatório. Recomenda-se reabrir a sessão no Redline, posicionar o mouse fora da célula e, se necessário, alargar a coluna **Summary** para ler o nome completo do arquivo antes de submeter a resposta final na plataforma.

---

### Pergunta 10 — Nome da nota deixada pelo atacante na área de trabalho (com extensão)

O ransomware deixa uma nota de resgate tanto na raiz da Área de Trabalho quanto dentro das pastas afetadas (ex.: `Desktop\Finance`). O nome do arquivo de nota, já incorporando o identificador único da infecção, aparece na listagem do Desktop:

![Redline - Nota de resgate na pasta Desktop\Finance](./images/Desktop_Note.png)

```
Full Path:  C:\Users\John Coleman\Desktop\Finance\t48s39la-readme.txt
File Name:  t48s39la-readme.txt
Size:       6.621 Kilobytes
MD5:        cb48d7c22e073fd8f36013dc8ac749fa
```

> **Resposta:** `t48s39la-readme.txt`

---

### Pergunta 11 — Nome do arquivo deixado na pasta "Links for United States" (Favorites)

O atacante também criou um atalho (`.url`) dentro da pasta de favoritos do navegador, em `C:\Users\John Coleman\Favorites\Links for United States\`:

![Redline - Arquivo deixado em Favorites\Links for United States](./images/File_in_Favorites.png)

```
Full Path:  C:\Users\John Coleman\Favorites\Links for United States\GobiernoUSA.gov.url.t48s39la
File Name:  GobiernoUSA.gov.url.t48s39la
Size:       362 Bytes
MD5:        5d47b2c46690a20925769a4718eb269f
```

> **Resposta:** `GobiernoUSA.gov.url.t48s39la`

---

### Pergunta 12 — Arquivo oculto de 0 bytes criado na Área de Trabalho

Um arquivo de bloqueio (*lock file*), característico do REvil/Sodinokibi para sinalizar que a criptografia daquele host/sessão já foi concluída (evitando reexecução), é encontrado oculto na raiz do Desktop:

![Redline - Arquivo de lock de 0 bytes no Desktop](./images/File_if_0_Bytes.png)

```
Full Path:  C:\Users\John Coleman\Desktop\d60dff40.lock
File Name:  d60dff40.lock
Size:       0 Bytes
Attributes: Hidden, Archive
MD5:        d41d8cd98f00b204e9800998ecf8427e  (hash padrão de arquivo vazio)
```

> **Resposta:** `d60dff40.lock`

---

### Pergunta 13 — Hash MD5 do "decryptor" baixado pelo usuário (que falhou)

Desesperado para recuperar seus arquivos, o usuário baixou uma ferramenta de "decryptor" gratuita encontrada na internet e a salvou diretamente na Área de Trabalho:

![Redline - Arquivo do decryptor falso na Área de Trabalho](./images/MD5_of_Decryptor_File.png)

```
Full Path:  C:\Users\John Coleman\Desktop\d.e.c.r.yp.tor.exe
File Name:  d.e.c.r.yp.tor.exe
Size:       66.5 Kilobytes
MD5:        f617af8c0d276682fdf528bb3e72560b
PEInfo:     Executable | Peak Entropy: 1.049 (muito baixa para um binário legítimo compactado)
```

Submetendo o hash do arquivo ao **VirusTotal**, o resultado confirma que a própria ferramenta "decryptor" é, na realidade, mais um artefato malicioso ligado à mesma família REvil/Sodinokibi (64 de 70 motores de antivírus classificam o arquivo como malicioso):

![VirusTotal - Detecção do falso decryptor como REvil/Sodinokibi](./images/Tree_Malwares.png)

```
Detecção:        64/70 security vendors flagged this file as malicious
Popular threat label: trojan.sodinokibi/revil
Threat categories: trojan, ransomware
Family labels:     sodinokibi, revil, sodin
Code insights:     "The sample is identified as the REvil (Sodinokibi) Ransomware Decryptor
                    tool (internal project 're2' / 'rwdec'). It shares core codebase components
                    with the REvil ransomware strain, including Russian language/locale checks
                    (is_ru_speak), shadow copy deletion routines, UAC bypass mechanisms, and
                    cryptographic implementations (Curve25519/Salsa20/AES) utilized to process
                    and restore encrypted victim files using hardcoded and derived private keys."
```

> **Resposta:** `f617af8c0d276682fdf528bb3e72560b`

---

### Pergunta 14 — URL fornecida na nota de resgate para decifrar um arquivo gratuitamente

A nota de resgate (`t48s39la-readme.txt`) orienta a vítima a acessar um endereço na *clearnet*, acessível por um navegador comum, para decifrar um único arquivo gratuitamente como "prova" de que a decriptação funciona. O histórico de navegação (**Browser URL History**) do Internet Explorer confirma que o usuário de fato acessou esse link:

![Redline - Browser URL History, acesso ao site do decryptor.top](./images/Decryptor_URL.png)

```
URL:            http://decryptor.top/644E7C8EFA02FBB7
Last Visited:   2021-08-02 19:48:23Z
Browser Name:   Internet Explorer
Browser Version: 11.0.9600.19100
Profile:        John Coleman
```

> **Resposta:** `http://decryptor.top/644E7C8EFA02FBB7`

---

### Pergunta 15 — Três nomes associados ao malware que infectou o host (ordem alfabética)

Conforme confirmado pela análise do VirusTotal (seção *Family labels* / *Popular threat label*), o malware responsável pelo incidente é conhecido publicamente por três nomes/aliases equivalentes:

> **Resposta:** `REvil, Sodin, Sodinokibi`

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. ENTREGA (T1189/T1204.002)                                                │
│    Usuário baixa "WinRAR2021.exe" de http://192.168.75.129:4748/Documents/  │
│    (MD5: 890a58f200dfff23165df9e1b088e58f, 164 KB) e executa o instalador   │
│    falso a partir de C:\Users\John Coleman\Downloads\                      │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. EXECUÇÃO / IMPACTO — RANSOMWARE REVIL/SODINOKIBI (T1486)                 │
│    ├─ Criptografa arquivos do usuário, renomeando-os com a extensão        │
│    │  ".t48s39la" (48 arquivos afetados)                                   │
│    ├─ Cria nota de resgate "t48s39la-readme.txt" no Desktop e em pastas    │
│    │  afetadas (ex.: Desktop\Finance)                                      │
│    ├─ Cria arquivo de lock "d60dff40.lock" (0 bytes, oculto) no Desktop    │
│    ├─ Cria atalho malicioso em Favorites\Links for United States\         │
│    │  "GobiernoUSA.gov.url.t48s39la"                                       │
│    └─ Altera o papel de parede para uma imagem .bmp de aviso em           │
│       C:\Users\John Coleman\AppData\Local\Temp\                           │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. TENTATIVA DE RECUPERAÇÃO PELA VÍTIMA                                     │
│    ├─ Usuário acessa http://decryptor.top/644E7C8EFA02FBB7 (URL fornecida  │
│    │  na própria nota de resgate) via Internet Explorer                   │
│    └─ Usuário baixa um "decryptor" (d.e.c.r.yp.tor.exe, MD5:              │
│       f617af8c0d276682fdf528bb3e72560b) que, na verdade, é outro           │
│       artefato malicioso da mesma família REvil/Sodinokibi                │
│       (64/70 detecções no VirusTotal) — a recuperação falha               │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Nome completo do funcionário | `John Coleman` |
| 2 | Sistema operacional | `Windows 7 Home Premium 7601 Service Pack 1` |
| 3 | Executável malicioso aberto | `WinRAR2021.exe` |
| 4 | URL completa de download | `http://192.168.75.129:4748/Documents/WinRAR2021.exe` |
| 5 | MD5 do binário | `890a58f200dfff23165df9e1b088e58f` |
| 6 | Tamanho do binário | `164 KB` |
| 7 | Extensão de renomeação | `.t48s39la` |
| 8 | Quantidade de arquivos renomeados | `48` |
| 9 | Caminho do papel de parede | `C:\Users\John Coleman\AppData\Local\Temp\<arquivo>.bmp` (nome parcialmente coberto pelo cursor no print — ver observação na Pergunta 9) |
| 10 | Nome da nota de resgate | `t48s39la-readme.txt` |
| 11 | Arquivo em "Links for United States" | `GobiernoUSA.gov.url.t48s39la` |
| 12 | Arquivo oculto de 0 bytes | `d60dff40.lock` |
| 13 | MD5 do decryptor falso | `f617af8c0d276682fdf528bb3e72560b` |
| 14 | URL de decriptação gratuita | `http://decryptor.top/644E7C8EFA02FBB7` |
| 15 | Três nomes do malware (alfabética) | `REvil, Sodin, Sodinokibi` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Arquivo | `C:\Users\John Coleman\Downloads\WinRAR2021.exe` (MD5: `890a58f200dfff23165df9e1b088e58f`) |
| Arquivo | `C:\Users\John Coleman\Desktop\d.e.c.r.yp.tor.exe` (MD5: `f617af8c0d276682fdf528bb3e72560b`) |
| Arquivo | `C:\Users\John Coleman\Desktop\d60dff40.lock` (0 bytes) |
| Arquivo | `t48s39la-readme.txt` (nota de resgate, múltiplas pastas) |
| Extensão | `.t48s39la` (arquivos criptografados) |
| Rede | `http://192.168.75.129:4748/Documents/WinRAR2021.exe` (origem do dropper) |
| Rede | `http://decryptor.top/644E7C8EFA02FBB7` (site de "prova de decriptação" do grupo REvil) |
| Família de malware | REvil / Sodin / Sodinokibi (Ransomware-as-a-Service) |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Phishing / Drive-by / Trojanized Software | T1204.002 / T1189 | Usuário baixa e executa `WinRAR2021.exe` disfarçado de instalador legítimo |
| Data Encrypted for Impact | T1486 | 48 arquivos renomeados com extensão `.t48s39la` |
| Defacement (Internal) | T1491.001 | Papel de parede alterado para imagem de aviso de resgate |
| Inhibit System Recovery | T1490 | Comportamento característico do REvil de apagar Shadow Copies (confirmado pela análise de código do VirusTotal) |
| User Execution: Malicious File | T1204.002 | Execução do suposto "decryptor" baixado da internet |
| Masquerading | T1036 | Nome `WinRAR2021.exe` imitando software legítimo (WinRAR) |

---

## 8. Referências

- [TryHackMe — RevilCorp](https://tryhackme.com/room/revilcorp)
- [FireEye Redline®](https://www.mandiant.com/resources/redline)
- [VirusTotal](https://www.virustotal.com/)
- [MITRE ATT&CK — T1486 Data Encrypted for Impact](https://attack.mitre.org/techniques/T1486/)
- [MITRE ATT&CK — T1490 Inhibit System Recovery](https://attack.mitre.org/techniques/T1490/)

---