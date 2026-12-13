# Writeup — IronShade (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [IronShade](https://tryhackme.com/room/ironshade) — Advent of Cyber 2026, Dia 12 |
| **Categoria** | DFIR / Forense de Linux / Análise de Backdoor e Persistência |
| **Ferramenta principal** | Shell Linux (`ls`, `ps`, `grep`, `zgrep`, `dpkg`, `systemctl`, `file`, `cat`) |
| **Host comprometido** | `cybertees` — Machine ID `dc7c8ac5c09a4bbfaf3d09d399f10d96` |
| **Ameaça identificada** | Conta de backdoor `mircoservice`, cronjob de persistência, processo oculto, serviços maliciosos e pacote suspeito |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | 05/08 a 06/08 (eventos históricos) e 11/12/2026 (investigação) |

---

## 1. Contexto do incidente

Sem muito tempo para respirar, McSkidy recebe um alerta de que o servidor **cybertees** pode estar infectado. A investigação é toda de DFIR: reconstruir quem criou o acesso, como ele se mantém no sistema e o que está rodando por baixo dos panos. A equipe acessa o host por SSH com a conta `ubuntu`, usa `sudo` para ler os logs do sistema e percorre o disco, os processos e os serviços em busca de qualquer coisa fora do padrão.

![TryHackMe - Estado da máquina ao iniciar a investigação](./images/Id_of_Machine.png)

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| `cat /etc/machine-id` / `hostname` | Identificação do host investigado |
| `sudo grep` / `sudo zgrep` | Busca em `/var/log/auth.log*` (incluindo arquivos rotacionados e `.gz`) |
| `ps aux` | Lista de processos em execução |
| `ls -lha` / `ls -lat` | Inspeção de diretórios e arquivos, incluindo ocultos |
| `systemctl list-unit-files` | Serviços habilitados no boot |
| `sudo zgrep ... /var/log/dpkg.log*` | Histórico de instalação de pacotes |
| `dpkg -s` | Metadados de pacote instalado |
| `file` | Identificação do tipo de binário |

---

## 3. Respostas das perguntas

### Pergunta 1 — Qual é o Machine ID da máquina investigada?

O `hostname` retorna `cybertees`, e o arquivo `/etc/machine-id` contém o identificador único da instalação:

![Terminal - hostname e cat /etc/machine-id](./images/Id_of_Machine.png)

```
ubuntu@cybertees:~$ hostname
cybertees
ubuntu@cybertees:~$ cat /etc/machine-id
dc7c8ac5c09a4bbfaf3d09d399f10d96
```

> **Resposta:** `dc7c8ac5c09a4bbfaf3d09d399f10d96`

---

### Pergunta 2 — Qual conta de backdoor foi criada no servidor?

Buscando eventos de criação de usuário no log de autenticação com `sudo grep -aEi 'useradd|adduser|new user' /var/log/auth.log`, a entrada relevante aparece em `05/08 22:05:33`: o `useradd` criou a conta `mircoservice` (UID 1001, GID 1001, home `/home/mircoservice`, shell `/bin/bash`), com origem em `/dev/pts/0`:

![Terminal - Log de criação do usuário mircoservice via useradd](./images/User_Created.png)

```
Aug  5 22:05:33 cybertees useradd[2067]: new user: name=mircoservice,
UID=1001, GID=1001, home=/home/mircoservice, shell=/bin/bash, from=/dev/pts/0
```

A conta aparece também no `/etc/passwd`, com shell interativo e sem nenhum motivo aparente para existir no sistema:

![Terminal - /etc/passwd listando a conta mircoservice com shell /bin/bash](./images/User_Created_Backdorr.png)

```
mircoservice:x:1001:1001:,,,:/home/mircoservice:/bin/bash
```

> **Resposta:** `mircoservice`
>
> *Observação de evidência:* o `zgrep` sobre os arquivos rotacionados também encontra a criação de outra conta, `badactor` (UID 1001, em `Jul 2 21:40:33`, em `auth.log.1`). A sala trata `mircoservice` como o backdoor, e é a conta usada nos logins SSH bem-sucedidos e nos cronjobs, então é ela que responde a pergunta.

---

### Pergunta 3 — Qual é o cronjob configurado pelo atacante para persistência?

Varrendo `/etc/cron*` e `/var/spool/cron/` por referências ao binário suspeito, o único resultado é a crontab do **root**, linha 28:

![Terminal - grep no crontab do root revelando @reboot /home/mircoservice/printer_app](./images/Cronjob_for_Persistence.png)

```
$ sudo grep -R -n "printer_app" /etc/cron* /var/spool/cron/ 2>/dev/null
/var/spool/cron/crontabs/root:28:@reboot /home/mircoservice/printer_app
```

Como a entrada fica no crontab do root, o binário `printer_app` é executado com privilégio máximo a cada reinicialização do sistema.

> **Resposta:** `@reboot /home/mircoservice/printer_app`

---

### Pergunta 4 — Qual é o processo oculto suspeito da conta de backdoor?

Listando os processos com `ps aux`, aparece um processo do usuário `root` cujo caminho é `/home/mircoservice/.tmp/.strokes`. O nome começa com ponto, o que o esconde da listagem padrão de arquivos, e o binário fica dentro da pasta do backdoor:

![Terminal - ps aux revelando /home/mircoservice/.tmp/.strokes rodando como root](./images/Keystroks_Running_Backdoor.png)

```
root  575  0.0  0.0  2364  512 ?  Ss  19:40  0:00  /home/mircoservice/.tmp/.strokes
```

> **Resposta:** `.strokes`

---

### Pergunta 5 — Quantos processos estão rodando a partir do diretório da conta de backdoor?

Com o `ps aux` filtrado pelo caminho `/home/mircoservice`, encontram-se dois processos rodando a partir do diretório do backdoor: o `.strokes` (PID 575), dentro de `.tmp`, e o `printer_app` (PID 893), na raiz da home:

![Terminal - ls da home mircoservice e processos rodando a partir dela](./images/2_Process_Running_in_Directory.png)

```
root  575  ... /home/mircoservice/.tmp/.strokes
root  893  ... /home/mircoservice/printer_app
```

> **Resposta:** `2`

---

### Pergunta 6 — Qual é o nome do arquivo oculto na memória a partir do diretório raiz?

Listando a raiz do sistema com `ls -lah /`, o arquivo oculto de executável que se destaca é `.systmd` (17K, binário com permissão de execução, de 2024). Ele se passa pelo nome legítimo `systemd` para não chamar atenção:

![Terminal - ls -lah / mostrando o arquivo oculto .systmd na raiz](./images/Sysmd_Root_Directory.png)

```
-rwxr-xr-x  1 root root   17K Jul  2  2024 .systmd
-rw-r--r--  1 root root  191 Dec 11 19:40 .badr-info
```

> **Resposta:** `.systmd`
>
> *Observação de evidência:* a raiz também contém `.badr-info` (191 bytes, modificado em 11/12 às 19:40), o que sugere um segundo artefato oculto ligado ao serviço `badr`. A pergunta pede o arquivo "em memória" e o print mostra apenas a listagem de disco, então a resposta de `.systmd` se baseia no binário executável com nome que imita o `systemd`.

---

### Pergunta 7 — Quais serviços suspeitos foram instalados no servidor? (ordem alfabética)

Listando as unidades de serviço habilitadas com `systemctl list-unit-files`, e cruzando com os arquivos em `/etc/systemd/system/`, aparecem dois serviços criados fora do padrão, com data de agosto de 2024 e permissão de root: `badr.service` e `strokes.service`:

![Terminal - systemctl list-unit-files e ls de /etc/systemd/system/](./images/Suspicious_Services.png)

```
$ systemctl list-unit-files --type=service | grep -Ei 'badr|systm|printer'
badr.service                enabled  enabled
$ sudo ls -lat /etc/systemd/system/
-rw-r--r-- 1 root root 165 Aug  6  2024 backup.service
-rw-r--r-- 1 root root 134 Aug  6  2024 strokes.service
```

Em ordem alfabética: `badr.service, strokes.service`.

> **Resposta:** `badr.service, strokes.service`

---

### Pergunta 8 — Quando a conta de backdoor foi criada no sistema infectado?

Pelo mesmo log de `useradd` da Pergunta 2, o horário de criação da conta `mircoservice` é `Aug 5 22:05:33`, registrado pelo processo `useradd[2067]`:

![Terminal - Horário de criação da conta mircoservice no auth.log](./images/User_Created.png)

> **Resposta:** `Aug 5 22:05:33`

---

### Pergunta 9 — De qual IP foram observadas múltiplas conexões SSH contra a conta de backdoor?

Buscando os logins SSH com `sudo zgrep -a 'Accepted'` e `Failed` no `auth.log`, todas as tentativas contra `mircoservice` vêm do mesmo endereço, `10.11.75.247`:

![Terminal - Tentativas de login SSH contra mircoservice a partir de 10.11.75.247](./images/IP_of_Brute_Force.png)

```
Failed password for mircoservice from 10.11.75.247 port 54649 ssh2
Failed password for mircoservice from 10.11.75.247 port 64855 ssh2
Accepted password for mircoservice from 10.11.75.247 port 51472 ssh2
```

> **Resposta:** `10.11.75.247`

---

### Pergunta 10 — Quantas tentativas de login SSH falhas foram observadas na conta de backdoor?

Contando as linhas `Failed password for mircoservice` do `auth.log`, e expandindo as entradas marcadas como "message repeated N times", temos:

- 06/08 01:16:43 e 01:17:14: 2 tentativas
- 13/08 22:15:08 (porta 64855) + repetição de 2 em 22:15:16: 3 tentativas
- 13/08 22:15:44 (porta 64871) + repetição de 2 em 22:16:12: 3 tentativas

Total: **8 tentativas falhas** contra `mircoservice`. Não contei as três tentativas de `microservice` (grafia errada, "invalid user") de 05/08 22:08, porque elas não batem com o nome da conta de backdoor.

![Terminal - Logs de falhas SSH da conta mircoservice no auth.log](./images/Failed_Atemps_SSH.png)

> **Resposta:** `8`
>
> *Observação de evidência:* os prints mostram as linhas de falha e as repetições. O número total é calculado a partir delas, e o valor exato da resposta não aparece nos prints. Se a sala incluir a grafia `microservice` na contagem, o total sobe para 11.

---

### Pergunta 11 — Qual pacote malicioso foi instalado no host?

Consultando o histórico de pacotes com `sudo zgrep -ah ' install ' /var/log/dpkg.log*`, aparece a instalação de `pscanner:amd64` em `2024-08-06 01:10:20`, na mesma janela em que as outras peças do backdoor aparecem. O `dpkg -s pscanner` confirma a versão `1.5` e o mantenedor `johnnyEng`:

![Terminal - dpkg -s pscanner com os metadados do pacote](./images/Flag_Psscaner.png)

```
2024-08-06 01:10:20 install pscanner:amd64 <none> 1.5

$ dpkg -s pscanner
Package: pscanner
Status: install ok installed
Maintainer: johnnyEng
Version: 1.5
```

> **Resposta:** `pscanner`

---

### Pergunta 12 — Qual é o código secreto encontrado nos metadados do pacote suspeito?

O campo `Description` do pacote `pscanner` traz o código escondido nos metadados do próprio pacote, visível com `dpkg -s`:

![Terminal - Campo Description do pacote pscanner com o código secreto](./images/Malicious_Package_Installed.png)

```
Description: Secret_code{_tRy_Hack_ME_}
```

> **Resposta:** `Secret_code{_tRy_Hack_ME_}`

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. ACESSO INICIAL POR FORÇA BRUTA SSH (T1110.001)                          │
│    └─ Tentativas de senha vindas de 10.11.75.247 contra o usuário          │
│       mircoservice, seguidas de login bem-sucedido em 06/08 00:28          │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. CRIAÇÃO DE CONTA DE BACKDOOR (T1136.001)                                │
│    └─ useradd cria mircoservice (UID 1001, shell /bin/bash) em             │
│       05/08 22:05:33, com home em /home/mircoservice                       │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. PERSISTÊNCIA VIA CRONJOB (T1053.003)                                    │
│    └─ Crontab do root executa @reboot /home/mircoservice/printer_app       │
│       a cada inicialização do sistema                                      │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. OCULTAÇÃO EM DIRETÓRIO E PROCESSO (T1564.001 / T1036)                   │
│    └─ Diretório oculto /home/mircoservice/.tmp com binário .strokes        │
│       rodando como root, sem nome que revele a função                      │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. SERVIÇOS MALICIOSOS NO SYSTEMD (T1543.002)                              │
│    └─ badr.service e strokes.service habilitados para iniciar com          │
│       o sistema, apontando para os binários ocultos                        │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 6. PACOTE MALICIOSO INSTALADO (T1195)                                      │
│    └─ pscanner 1.5 instalado via dpkg em 06/08/2024 01:10:20,              │
│       com "Secret_code" escondido na descrição do pacote                   │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Machine ID | `dc7c8ac5c09a4bbfaf3d09d399f10d96` |
| 2 | Conta de backdoor criada | `mircoservice` |
| 3 | Cronjob de persistência | `@reboot /home/mircoservice/printer_app` |
| 4 | Processo oculto suspeito | `.strokes` |
| 5 | Processos rodando do diretório do backdoor | `2` |
| 6 | Arquivo oculto na memória a partir da raiz | `.systmd` |
| 7 | Serviços suspeitos (ordem alfabética) | `badr.service, strokes.service` |
| 8 | Horário de criação da conta | `Aug 5 22:05:33` |
| 9 | IP com múltiplas conexões SSH | `10.11.75.247` |
| 10 | Tentativas de login SSH falhas | `8` |
| 11 | Pacote malicioso instalado | `pscanner` |
| 12 | Código secreto nos metadados | `Secret_code{_tRy_Hack_ME_}` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Host | `cybertees` (Machine ID `dc7c8ac5c09a4bbfaf3d09d399f10d96`) |
| Conta de backdoor | `mircoservice` (UID 1001, criada em 05/08 22:05:33) |
| Conta suspeita adicional | `badactor` (UID 1001, `auth.log.1`, em `Jul 2 21:40:33`) |
| IP de origem | `10.11.75.247` |
| Cronjob | `@reboot /home/mircoservice/printer_app` (crontab do root, linha 28) |
| Binários ocultos | `/home/mircoservice/.tmp/.strokes`, `/.systmd`, `/.badr-info` |
| Serviços | `badr.service`, `strokes.service` (em `/etc/systemd/system/`) |
| Pacote | `pscanner` 1.5 (mantenedor `johnnyEng`) |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Brute Force: Password Guessing | T1110.001 | Tentativas de senha contra `mircoservice` a partir de `10.11.75.247` |
| Valid Accounts | T1078 | Login SSH bem-sucedido em `mircoservice` em 06/08 00:28 |
| Create Account: Local Account | T1136.001 | `useradd mircoservice` em 05/08 22:05:33 |
| Scheduled Task/Job: Cron | T1053.003 | `@reboot /home/mircoservice/printer_app` no crontab do root |
| Hide Artifacts: Hidden Files and Directories | T1564.001 | Diretório `.tmp` e binários `.strokes`, `.systmd`, `.badr-info` |
| Masquerading | T1036 | Binário `.systmd` imitando o nome do `systemd` |
| Create or Modify System Process: Systemd Service | T1543.002 | `badr.service` e `strokes.service` em `/etc/systemd/system/` |
| Supply Chain Compromise | T1195 | Pacote `pscanner` instalado via `dpkg` |

---

## 8. Referências

- [TryHackMe — IronShade](https://tryhackme.com/room/ironshade)
- [MITRE ATT&CK — T1110.001 Brute Force: Password Guessing](https://attack.mitre.org/techniques/T1110/001/)
- [MITRE ATT&CK — T1136.001 Create Account: Local Account](https://attack.mitre.org/techniques/T1136/001/)
- [MITRE ATT&CK — T1053.003 Scheduled Task/Job: Cron](https://attack.mitre.org/techniques/T1053/003/)
- [MITRE ATT&CK — T1564.001 Hide Artifacts: Hidden Files and Directories](https://attack.mitre.org/techniques/T1564/001/)
- [MITRE ATT&CK — T1543.002 Create or Modify System Process: Systemd Service](https://attack.mitre.org/techniques/T1543/002/)

---
