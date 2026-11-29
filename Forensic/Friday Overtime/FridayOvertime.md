# Writeup — Friday Overtime (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Friday Overtime](https://tryhackme.com/room/fridayovertime) |
| **Categoria** | DFIR / Cyber Threat Intelligence / Malware Analysis |
| **Ferramenta principal** | DocIntel + terminal Linux (`sha1sum`) + fontes OSINT (ESET, MITRE ATT&CK, VirusTotal, CyberChef) |
| **Organização afetada** | SwiftSpend Finance |
| **Ameaça identificada** | MgBot, framework modular de malware do grupo Evasive Panda (Daggerfly) |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | 08/12/2023 (data de detecção informada no documento) |

---

## 1. Contexto do incidente

A **SwiftSpend Finance** enviou à equipe de inteligência da **PandaProbe Intelligence** um documento urgente, registrado na plataforma **DocIntel**, relatando um conjunto de arquivos maliciosos detectado em 08/12/2023, com mais de 9000 sistemas infectados e natureza ainda desconhecida (suspeita de RAT). As amostras foram anexadas em um arquivo protegido por senha (`samples.zip`). Na máquina da analista (`ericatracy`), as DLLs foram extraídas, o hash de uma delas foi calculado e, com apoio de fontes abertas, as amostras foram associadas aos plugins do framework **MgBot**, usado pelo grupo APT **Evasive Panda**. A partir daí, foram levantados a técnica MITRE ATT&CK, a URL de download, o servidor de comando e controle (C&C) e um artefato Android relacionado ao mesmo IP.

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| DocIntel | Leitura do documento enviado pela SwiftSpend Finance e obtenção das amostras |
| `unzip` / `sha1sum` | Extração do `samples.zip` e cálculo do hash SHA1 |
| [Relatório da ESET](https://www.eset.com/blog/en/research/evasive-panda-apt-group-malware-updates-popular-chinese-software/) | Identificação do framework, dos plugins e dos indicadores de rede |
| MITRE ATT&CK | Identificação da técnica associada ao `pRsm.dll` |
| CyberChef | *Defang* da URL e do endereço IP |
| VirusTotal | Análise das relações do IP do servidor C&C |

---

## 3. Respostas das perguntas

### Pergunta 1 — Quem compartilhou as amostras de malware?

Na página inicial do **DocIntel**, o documento *Urgent: Malicious Malware Artefacts Detected*, da fonte **SwiftSpend Finance**, é assinado por Oliver Bennett, da *Cybersecurity Division*:

![DocIntel - Documento assinado por Oliver Bennett](./images/Who_Shared_Malware.png)

```
Documento:  Urgent: Malicious Malware Artefacts Detected
Fonte:      SwiftSpend Finance
Registrado: 2023-12-07T23:10:51.5503900
Assinatura: Oliver Bennett — Cybersecurity Division
E-mail:     oliver.bennett@swiftspend.finance
```

> **Resposta:** `Oliver Bennett`

---

### Pergunta 2 — Hash SHA1 do arquivo "pRsm.dll" dentro do samples.zip

O documento informa a senha do arquivo anexado (`Panda321!`). Após baixar o `samples.zip`, ele foi extraído e o hash calculado com `sha1sum`:

![Terminal - Extração do samples.zip e SHA1 do pRsm.dll](./images/Sha-1_pRsm.png)

```
$ unzip samples.zip
  inflating: cbmrpa.dll
  inflating: maillfpassword.dll
  inflating: pRsm.dll
  inflating: qmsdp.dll
  inflating: wcdbcrk.dll

$ sha1sum pRsm.dll
9d1ecbbe8637fed0d89fca1af35ea821277ad2e8  pRsm.dll
```

> **Resposta:** `9d1ecbbe8637fed0d89fca1af35ea821277ad2e8`

---

### Pergunta 3 — Framework de malware que utiliza essas DLLs como módulos

A pesquisa pelas amostras leva ao relatório da **ESET** sobre o grupo **Evasive Panda**, que descreve o **MgBot** como o principal backdoor do grupo, com um conjunto de plugins em formato DLL. Os nomes dos cinco arquivos do `samples.zip` aparecem na lista de plugins, e o SHA1 do `pRsm.dll` publicado nos IOCs é idêntico ao calculado na Pergunta 2:

![ESET - Relatório sobre o Evasive Panda e o backdoor MgBot](./images/Malware_Framework_Utilize_This_Samples_DLLs.png)

```
Relatório:  Evasive Panda APT group delivers malware via updates for popular Chinese software
Autor:      Facundo Muñoz (ESET Research), 26/04/2023
Grupo:      Evasive Panda (BRONZE HIGHLAND / Daggerfly)
Framework:  MgBot
```

> **Resposta:** `MgBot`

---

### Pergunta 4 — Técnica MITRE ATT&CK ligada ao uso do pRsm.dll

Na tabela de plugins do relatório, o `pRsm.dll` tem a função de capturar os fluxos de áudio de entrada e saída (*Captures input and output audio streams*). No **MITRE ATT&CK**, esse comportamento corresponde à técnica **Audio Capture**, da tática *Collection*:

![ESET e MITRE ATT&CK - pRsm.dll e a técnica T1123](./images/T1123_Technique.png)

```
Plugin:   pRsm.dll
Função:   Captures input and output audio streams.
Técnica:  T1123 — Audio Capture
Tática:   Collection
```

> **Resposta:** `T1123`

---

### Pergunta 5 — URL (defanged no CyberChef) do download malicioso visto pela primeira vez em 2020-11-02

A *Table 1* do relatório da ESET lista os locais de download malicioso. A URL com *first seen* em `2020-11-02` foi processada no **CyberChef** com a operação **Defang URL** (opções *Escape dots*, *Escape http* e *Escape ://*):

![ESET e CyberChef - Defang da URL de download](./images/URL_2020_Defang.png)

```
First seen: 2020-11-02
Operação:   Defang URL
Output:     hxxp[://]update[.]browser[.]qq[.]com/qmbs/QQ/QQUrlMgr_QQ88_4296.exe
```

> **Resposta:** `hxxp[://]update[.]browser[.]qq[.]com/qmbs/QQ/QQUrlMgr_QQ88_4296.exe`

---

### Pergunta 6 — IP (defanged no CyberChef) do servidor C&C detectado pela primeira vez em 2020-09-14

Na seção **Network** dos IOCs do relatório, o IP com *first seen* em `2020-09-14` é identificado como servidor C&C do MgBot. Ele foi processado com a operação **Defang IP Addresses**:

![ESET e CyberChef - Defang do IP do servidor C&C](./images/IP_Address_Defang_2020.png)

```
First seen: 2020-09-14
Provedor:   AS55933 Cloudie Limited (conforme o relatório)
Detalhe:    MgBot C&C server
Operação:   Defang IP Addresses
Output:     122[.]10[.]90[.]12
```

> **Resposta:** `122[.]10[.]90[.]12`

---

### Pergunta 7 — Hash MD5 do spyware da família SpyAgent hospedado no mesmo IP, voltado a Android (junho de 2025)

Pesquisando o IP `122.10.90.12` no **VirusTotal**, a aba **Relations** mostra em *Communicating Files* quatro arquivos, dos quais apenas um é do tipo **Android**. O nome desse arquivo é uma sequência de 32 caracteres hexadecimais, o formato de um hash MD5:

![VirusTotal - Arquivo Android relacionado ao IP 122.10.90.12](./images/Spyware_Agent_Payment.png)

```
IP:         122.10.90.12 (8/92 detecções)
Seção:      Relations > Communicating Files
Scanned:    2025-12-02
Detecções:  41/67
Tipo:       Android
Nome:       951F41930489A8BFE963FCED5D8DFD79
```

> **Resposta:** `951F41930489A8BFE963FCED5D8DFD79`
>
> *Observação de evidência:* o print não exibe o rótulo de família **SpyAgent** nem uma data de junho de 2025; a coluna **Scanned** mostra `2025-12-02`, a data de análise listada na tabela. Para documentar esses dois pontos, recomenda-se abrir o arquivo no VirusTotal e capturar as abas **Detection** e **Details** (campos *Family labels*, *MD5* e *History*). O VirusTotal também mostra hoje o IP sob o **AS134548 (DXTL Tseung Kwan O Service)**, diferente do AS55933 citado no relatório de 2023.

---

## 4. Cadeia de ataque (Kill Chain)

> A cadeia abaixo combina as amostras recebidas com o comportamento descrito no relatório público da ESET. O documento da SwiftSpend Finance não informa o vetor de infecção, a persistência nem o tráfego de rede observado no ambiente.

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. ENTREGA (campanha descrita pela ESET)                                   │
│    Canal de atualização de software legítimo (Tencent QQ) entrega o        │
│    instalador a partir de                                                  │
│    hxxp[://]update[.]browser[.]qq[.]com/qmbs/QQ/QQUrlMgr_QQ88_4296.exe     │
│    (primeira detecção: 2020-11-02)                                         │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. INSTALAÇÃO E PERSISTÊNCIA — BACKDOOR MGBOT (T1543.003)                  │
│    └─ O instalador implanta o MgBot, executado como serviço do Windows     │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. COLETA — PLUGINS PRESENTES EM samples.zip                               │
│    ├─ pRsm.dll ............. captura de áudio de entrada e saída (T1123)   │
│    ├─ cbmrpa.dll ........... área de transferência e registro USBSTOR      │
│    ├─ maillfpassword.dll ... credenciais do Outlook e do Foxmail           │
│    ├─ qmsdp.dll ............ histórico de mensagens do Tencent QQ          │
│    └─ wcdbcrk.dll .......... informações do Tencent WeChat                 │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. COMANDO E CONTROLE / EXFILTRAÇÃO (T1095 / T1041)                        │
│    └─ Servidor C&C 122[.]10[.]90[.]12 (primeira detecção: 2020-09-14)      │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Quem compartilhou as amostras | `Oliver Bennett` |
| 2 | SHA1 do `pRsm.dll` | `9d1ecbbe8637fed0d89fca1af35ea821277ad2e8` |
| 3 | Framework de malware | `MgBot` |
| 4 | Técnica MITRE ATT&CK do `pRsm.dll` | `T1123` |
| 5 | URL de download (2020-11-02) | `hxxp[://]update[.]browser[.]qq[.]com/qmbs/QQ/QQUrlMgr_QQ88_4296.exe` |
| 6 | IP do servidor C&C (2020-09-14) | `122[.]10[.]90[.]12` |
| 7 | MD5 do spyware Android | `951F41930489A8BFE963FCED5D8DFD79` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Arquivo | `pRsm.dll` (SHA1: `9d1ecbbe8637fed0d89fca1af35ea821277ad2e8`) |
| Arquivo | `cbmrpa.dll` (SHA1: `22532a8c8594cd8a3294e68ceb56accf37a613b3`)* |
| Arquivo | `maillfpassword.dll` (SHA1: `8a98a023164b50dec5126eda270d394e06a144ff`)* |
| Arquivo | `qmsdp.dll` (SHA1: `0781a2b6eb656d110a3a8f60e8bce9d407e4c4ff`)* |
| Arquivo | `wcdbcrk.dll` (SHA1: `10fb52e4a3d5d6bda0d22bb7c962bde95b8da3dd`)* |
| Arquivo | `QQUrlMgr_QQ88_4296.exe` (SHA1: `65b03630e186d9b6adc663c313b44ca122ca2079`)* |
| Arquivo (Android) | MD5: `951F41930489A8BFE963FCED5D8DFD79` |
| Rede | `hxxp[://]update[.]browser[.]qq[.]com/qmbs/QQ/QQUrlMgr_QQ88_4296.exe` (download malicioso) |
| Rede | `122[.]10[.]90[.]12` (C&C do MgBot) |
| Rede | `122[.]10[.]88[.]226` (C&C do MgBot)* |
| Família de malware | MgBot |

\* Valor obtido do relatório da ESET, não calculado nem observado durante esta investigação.

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Audio Capture | T1123 | `pRsm.dll` captura áudio de entrada e saída |
| Clipboard Data | T1115 | `cbmrpa.dll` captura texto copiado para a área de transferência |
| Credentials from Password Stores | T1555 | `maillfpassword.dll` rouba credenciais do Outlook e do Foxmail |
| Data from Local System | T1005 | `qmsdp.dll` e `wcdbcrk.dll` coletam dados do QQ e do WeChat |
| Create or Modify System Process: Windows Service | T1543.003 | Persistência do MgBot por serviço do Windows (relatório da ESET) |
| Non-Application Layer Protocol | T1095 | Comunicação com o C&C via TCP e UDP (relatório da ESET) |
| Exfiltration Over C2 Channel | T1041 | Envio dos dados coletados pelo canal de C&C (relatório da ESET) |

---

## 8. Referências

- [TryHackMe — Friday Overtime](https://tryhackme.com/room/fridayovertime)
- [ESET — Evasive Panda APT group delivers malware via updates for popular Chinese software](https://www.eset.com/blog/en/research/evasive-panda-apt-group-malware-updates-popular-chinese-software/)
- [MITRE ATT&CK — S1146 MgBot](https://attack.mitre.org/software/S1146/)
- [MITRE ATT&CK — T1123 Audio Capture](https://attack.mitre.org/techniques/T1123/)
- [CyberChef](https://gchq.github.io/CyberChef/)
- [VirusTotal](https://www.virustotal.com/)

---
