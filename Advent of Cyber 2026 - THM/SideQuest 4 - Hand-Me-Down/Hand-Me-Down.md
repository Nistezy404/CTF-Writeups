# Writeup — SQ4: Hand-Me-Down (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [SQ4: Hand-Me-Down](https://tryhackme.com/room/sq4-hand-me-down-t18) — Side Quest 4 |
| **Categoria** | DFIR / Análise de Processo, Memória e Credenciais em Windows |
| **Ferramenta principal** | PowerShell (`Get-Process`, `Get-AuthenticodeSignature`, `Get-FileHash`), `strings` e Process Explorer |
| **Host/Alvo** | Jump box Windows `TBL-JUMP-01` (`10.67.132.28`), acessado por RDP com a conta `testuser` |
| **Ameaça** | Binário `TimberlineHealthTray.exe` sem assinatura, com segredo exposto em dump de memória |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data** | 12/12/2026 |

---

## 1. Contexto do incidente

A Timberline Systems tem uma bandeja de monitoramento de saúde do dispositivo, o `TimberlineHealthTray.exe`, rodando na jump box `TBL-JUMP-01`. A equipe de resposta suspeita que o processo não é o que parece, já que não tem assinatura digital e seus dados de diagnóstico ficaram em arquivos de crash dump acessíveis. A tarefa é verificar o processo, localizar o dump, recuperar a chave de licença do agente de monitoramento e, por fim, chegar à flag root.

Os dados de acesso à VM são fornecidos pela própria sala (`testuser` / `Timberline2026!`), e a transferência do dump é feita pelo compartilhamento de RDP.

![Triagem do processo TimberlineHealthTray, assinatura e hash](./images/Triagem_Processo_Assinatura_Hash.png)

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| `Get-Process` / `Format-List` | Identificação do processo `TimberlineHealthTray` (PID 4560) e seu caminho |
| `Get-AuthenticodeSignature` | Verificação de assinatura digital do binário |
| `Get-FileHash -Algorithm SHA256` | Cálculo do hash do executável para pesquisa externa |
| VirusTotal (Pesquisar) | Consulta de reputação do hash (aba aberta no navegador) |
| FreeRDP + `\\tsclient\share` | Transferência do arquivo `svchost.exe.4392.dmp` para a máquina de análise |
| `strings -el` + `grep -i` | Extração de strings UTF-16LE do dump |
| `Get-ChildItem -Force -Recurse` | Busca por arquivos `.dmp` nos diretórios de dados do Timberline |
| Process Explorer | Visualização da árvore de processos e dos PIDs ativos |

---

## 3. Respostas das perguntas

### Pergunta 1 — Qual é a chave de licença do agente de monitoramento?

O processo `TimberlineHealthTray` (PID 4560, empresa `Timberline Systems`) foi inspecionado com `Get-Process`:

![Get-Process mostrando o TimberlineHealthTray e seu caminho](./images/Processo_Timberline_Propriedades.png)

A verificação de assinatura mostrou `Status: NotSigned`, e o hash SHA256 foi calculado para consulta externa.

Na máquina de análise, o compartilhamento `\\tsclient\share` trazia o arquivo `svchost.exe.4392.dmp` (25,1 MB). Ele foi copiado para `/tmp/rdp-share` e pesquisado com `strings`:

![Credenciais RDP e dump compartilhado em tsclient](./images/Credenciais_RDP_Dump_Compartilhado.png)

![Terminal Linux com strings -el encontrando TDHA_LICENCE_KEY](./images/Strings_Licence_Key.png)

```
root@ip-10-67-123-248:/tmp/rdp-share# strings -el svchost.exe.4392.dmp | grep -i TDHA_LICENCE_KEY
TDHA_LICENCE_KEY=THM{cr4sh_dump5_n3v3r_f0rg3t}
```

> **Resposta:** `THM{cr4sh_dump5_n3v3r_f0rg3t}`
>
> *Observação de evidência:* o dump foi buscado com `strings -el` (UTF-16LE), que é o formato de strings do Windows. A chave aparece em memória de um processo chamado `svchost.exe`, e não do `TimberlineHealthTray`, que é o que a sala pede. Vale registrar isso como um indício de que o segredo foi copiado para outro processo.

---

### Pergunta 2 — Qual é a flag root?

Na máquina Windows, o diretório `C:\ProgramData\Timberline Systems\Device Health` contém as pastas `config`, `crashdumps` e `logs`. A busca recursiva por `*.dmp` retornou `Access denied` em `config`, mas `crashdumps` era legível e continha o `svchost.exe.4392.dmp` de 26.375.833 bytes, o mesmo dump que foi transferido.

![Get-ChildItem recursivo: config negado e crashdumps legível](./images/Crashdumps_Config_Negado.png)

Antes da escalação, o diretório de log foi usado para criar um arquivo de depuração e a variável `$trayPid` foi definida para o PID atual da bandeja (6816):

![Criação de TDHADEBUG.log e variável $trayPid](./images/Log_Debug_Variavel_TrayPid.png)

Depois de ganhar o acesso de root, o arquivo `root.txt` foi aberto no Notepad, no diretório `C:\Temp`, e contém a flag:

![Notepad com a flag root em C:\Temp\root](./images/Root_Flag_Notepad.png)

```
THM{4_d00r_k3pt_0p3n_f0r_y}
```

> **Resposta:** `THM{4_d00r_k3pt_0p3n_f0r_y}`
>
> *Observação de evidência:* a captura mostra o resultado final (o arquivo `root` em `C:\Temp`), mas não o momento exato da escalação de privilégio. A flag foi confirmada pela formatação pedida no campo de resposta (`***{*_****_****_****_***_*}`).

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. TRIAGEM DO PROCESSO SUSPEITO (TimberlineHealthTray, PID 4560)           │
│    └─ Binário sem assinatura digital (NotSigned) em                        │
│       C:\Program Files\Timberline Systems\Device Health\                   │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. EXTRAÇÃO DE MEMÓRIA DO PROCESSO (crash dump svchost.exe.4392.dmp)       │
│    └─ Dump de 25,1 MB encontrado em C:\ProgramData\...\crashdumps          │
│       e transferido ao atacante por RDP (\\tsclient\share)                 │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. BUSCA DE SEGREDOS NA MEMÓRIA (strings -el)                              │
│    └─ Variável TDHA_LICENCE_KEY encontrada em texto UTF-16LE               │
│       dentro do dump, sem criptografia em repouso                          │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. ACESSO AO DIRETÓRIO DE CONFIGURAÇÃO (ProgramData)                       │
│    └─ Get-ChildItem em config negado (PermissionDenied), mas               │
│       crashdumps legível. O dump foi a fonte do segredo                    │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. ESCALAÇÃO PARA ROOT E FLAG FINAL (C:\Temp\root.txt)                     │
│    └─ Arquivo "root" criado em C:\Temp contém a flag root.                 │
│       O caminho exato da escalação não aparece nas capturas                │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Chave de licença do agente de monitoramento | `THM{cr4sh_dump5_n3v3r_f0rg3t}` |
| 2 | Flag root | `THM{4_d00r_k3pt_0p3n_f0r_y}` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Processo | `TimberlineHealthTray.exe` (PID 4560, depois 6816) |
| Caminho | `C:\Program Files\Timberline Systems\Device Health\TimberlineHealthTray.exe` |
| Assinatura | `NotSigned` |
| SHA256 | `0B5CCEBA023D8A9027066A50B04223DEA424A3FDFB1A6C55277ED3CE805C59CA` |
| Dump de memória | `svchost.exe.4392.dmp` (26.375.833 bytes em `crashdumps`) |
| Segredo exposto | `TDHA_LICENCE_KEY` em memória |
| Processo suspeito adicional | `badr.exe` (PID 3332, em `C:\badr\badr.exe`) |

![Lista de processos ativos com badr.exe em C:\badr](./images/Processos_Ativos_Badr.png)

| Host | `TBL-JUMP-01` (`10.67.132.28`) |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Command and Scripting Interpreter: PowerShell | T1059.001 | Comandos de triagem executados no PowerShell do host |
| OS Credential Dumping | T1003 | Segredo recuperado de um dump de memória (classificação aproximada; ver observação) |
| Exfiltration Over Alternative Protocol (RDP) | T1048 | Dump transferido pelo compartilhamento `\\tsclient\share` |
| Access Token Manipulation / Privilege Escalation | T1068 | Acesso a `root.txt` em `C:\Temp` (caminho não capturado) |

> *Observação de evidência:* a sala não cita técnicas MITRE. O ID T1003 descreve dump de credenciais em geral, e T1003.001 é específico do LSASS, que não é o alvo aqui. T1068 é inferido, já que o caminho exato da escalação não aparece nas capturas.

---

## 8. Referências

- [TryHackMe — SQ4: Hand-Me-Down](https://tryhackme.com/room/sq4-hand-me-down-t18)
- [MITRE ATT&CK — T1059.001 PowerShell](https://attack.mitre.org/techniques/T1059/001/)
- [MITRE ATT&CK — T1003 OS Credential Dumping](https://attack.mitre.org/techniques/T1003/)
- [MITRE ATT&CK — T1048 Exfiltration Over Alternative Protocol](https://attack.mitre.org/techniques/T1048/)
- [MITRE ATT&CK — T1068 Exploitation for Privilege Escalation](https://attack.mitre.org/techniques/T1068/)

---
