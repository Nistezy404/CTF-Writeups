# Writeup — Behind Every Door (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Behind Every Door](https://tryhackme.com/room/directorybruteforcing-aoc2026-x8fj2k4rqp) — Advent of Cyber 2026, Dia 8 |
| **Categoria** | Enumeração Web / Directory Brute-Forcing |
| **Ferramenta principal** | `gobuster` (modo `dir`, wordlist `common.txt`) |
| **Host comprometido** | The Wareville Gazette CMS — `10.65.148.162` |
| **Ameaça identificada** | Painel administrativo não divulgado + arquivo `config.env` com credenciais em texto puro |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | 08/12/2026 |

---

## 1. Contexto do incidente

McSkidy vem observando o padrão dos **GET Bandits** (Echo e Techo) há alguns dias: eles não arrombam portas, clicam pela web até achar a única porta que ninguém lembrou de trancar. O próximo alvo parece ser **The Wareville Gazette**, o jornal local da cidade — e antes que os bandidos cheguem lá primeiro, McSkidy quer investigar o site e ver o que está escondido atrás da homepage.

![TryHackMe - Introdução da sala e objetivos de aprendizagem](./images/History.png)

Os objetivos da sala são explicar o que é de fato uma página "oculta", entender o conceito de **directory brute-forcing**, usar uma ferramenta real para descobrir páginas escondidas em um site e encontrar um arquivo de configuração exposto para logar em um painel administrativo.

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| `gobuster` (modo `dir`) | Força bruta de diretórios/arquivos no site da Gazette |
| Navegador (Firefox) | Acesso ao painel `/admin` e ao arquivo `/config.env` expostos |

---

## 3. Respostas das perguntas

### Pergunta 1 — Como chamamos quando uma ferramenta tenta automaticamente milhares de nomes possíveis de pasta/arquivo em um site para achar os que o desenvolvedor não linkou publicamente?

A sala explica que todo site é como um corredor de portas: algumas têm placa (`Home`, `About`, `Search`), outras não têm placa nenhuma mas ainda abrem se alguém tentar a maçaneta — um painel de admin, uma pasta de backup, um arquivo de configuração esquecido. A técnica de testar sistematicamente milhares desses caminhos possíveis é o **directory brute-forcing**:

![TryHackMe - Conceito de "hallway of doors" e portas sem placa](./images/Hidden_Directory.png)

```
Every website is a hallway of doors. Some doors have a sign. Some don't.

Websites have supply closets too: an admin login page, a folder of
backup files, a settings file a developer forgot to delete. None of
these are linked anywhere on the homepage, but the address still works
if you type it in directly.
```

> **Resposta:** `Directory brute-forcing`

---

### Pergunta 2 — Qual é o caminho do painel administrativo oculto que o Gobuster descobriu?

Rodando o `gobuster` em modo `dir` contra `http://10.65.148.162` com a wordlist `common.txt`, o scan varre milhares de caminhos possíveis e encontra, entre outros resultados, a pasta **`/admin`** com status `301` (redirecionamento), confirmando a existência de um painel administrativo não linkado na página pública:

![Terminal - Scan do Gobuster contra o site da Wareville Gazette](./images/Tool_Directory_Brute_Force.png)

```
===============================================================
Gobuster v3.6
===============================================================
[+] Url:                     http://10.65.148.162
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/dirb/wordlists/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/.hta                 (Status: 403) [Size: 278]
/admin                (Status: 301) [Size: 314] [--> http://10.65.148.162/admin/]
/.htaccess            (Status: 403) [Size: 278]
/.htpasswd            (Status: 403) [Size: 278]
/index.html           (Status: 200) [Size: 5548]
/server-status        (Status: 403) [Size: 278]
Progress: 4614 / 4615 (99.98%)
===============================================================
Finished
===============================================================
```

> **Resposta:** `/admin`

---

### Pergunta 3 — Qual é a senha de admin divulgada no arquivo `config.env`?

O mesmo tipo de varredura (e a mesma lógica de "portas sem placa") revela que o arquivo **`/config.env`** também está acessível publicamente no servidor. Acessando-o diretamente no navegador, ele expõe em texto puro o nome da aplicação e as credenciais do CMS:

![Navegador - Conteúdo exposto do arquivo config.env](./images/User_and_Pass.png)

```
APP_NAME=Wareville Gazette CMS
CMS_USERNAME=admin
CMS_PASSWORD=Gazette2026!
```

> **Resposta:** `Gazette2026!`

---

### Pergunta 4 — Qual é o valor da flag após logar no dashboard do painel administrativo?

Usando as credenciais extraídas do `config.env` (`admin` / `Gazette2026!`) para logar em `http://10.65.148.162/admin/`, o **Staff Dashboard** da Wareville Gazette CMS é liberado, exibindo artigos em rascunho, estatísticas do painel e, no topo da página, a flag capturada:

![Navegador - Dashboard do painel admin com a flag capturada](./images/Flag.png)

```
FLAG CAPTURED
THM{WEBSITE_HACKED001}

Staff Dashboard
3 Drafts · 128 Published · 1 Pending Review
```

> **Resposta:** `THM{WEBSITE_HACKED001}`

---

### Pergunta 5 — Encerramento da sala

A sala recomenda a quem gostou da tarefa conferir a sala **Enumeration & Brute Force** para praticar enumeração em um ambiente semelhante, porém diferente.

> **Resposta:** confirmação de leitura — sem flag associada, apenas o convite à sala [Enumeration & Brute Force](https://tryhackme.com/jr/enumerationbruteforce).

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. ENUMERAÇÃO DE DIRETÓRIOS (T1595.003)                                    │
│    └─ Gobuster varre http://10.65.148.162 com a wordlist common.txt,       │
│       testando milhares de caminhos não divulgados publicamente            │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. DESCOBERTA DO PAINEL ADMINISTRATIVO                                     │
│    └─ /admin retorna status 301, revelando uma porta sem placa:            │
│       um painel de login nunca linkado na página pública do jornal         │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. EXPOSIÇÃO DE ARQUIVO DE CONFIGURAÇÃO (T1552.001)                        │
│    └─ O mesmo scan encontra /config.env acessível publicamente, com        │
│       usuário e senha do CMS em texto puro                                 │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. USO DE CREDENCIAIS VÁLIDAS (T1078)                                      │
│    └─ Login em /admin com CMS_USERNAME=admin e                             │
│       CMS_PASSWORD=Gazette2026! extraídos do config.env                    │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. ACESSO AO PAINEL E CAPTURA DA FLAG                                      │
│    └─ Dashboard da Wareville Gazette CMS libera                            │
│       THM{WEBSITE_HACKED001}                                               │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Nome da técnica de testar milhares de caminhos | `Directory brute-forcing` |
| 2 | Caminho do painel admin descoberto pelo Gobuster | `/admin` |
| 3 | Senha de admin exposta no `config.env` | `Gazette2026!` |
| 4 | Flag do dashboard do painel admin | `THM{WEBSITE_HACKED001}` |
| 5 | Encerramento da sala | Sem flag — convite à sala Enumeration & Brute Force |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Host | `10.65.148.162` — The Wareville Gazette CMS |
| Caminho oculto exposto | `/admin` (painel administrativo, status 301) |
| Arquivo de configuração exposto | `/config.env` (credenciais do CMS em texto puro) |
| Credenciais expostas | `admin` / `Gazette2026!` |
| Flag | `THM{WEBSITE_HACKED001}` |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Active Scanning: Wordlist Scanning | T1595.003 | Varredura com `gobuster` e wordlist `common.txt` contra o host |
| Unsecured Credentials: Credentials In Files | T1552.001 | Arquivo `config.env` publicamente acessível com usuário/senha em texto puro |
| Valid Accounts | T1078 | Login no painel `/admin` usando as credenciais extraídas do `config.env` |

---

## 8. Referências

- [TryHackMe — Behind Every Door](https://tryhackme.com/room/directorybruteforcing-aoc2026-x8fj2k4rqp)
- [TryHackMe — Enumeration & Brute Force](https://tryhackme.com/jr/enumerationbruteforce)
- [MITRE ATT&CK — T1595.003 Active Scanning: Wordlist Scanning](https://attack.mitre.org/techniques/T1595/003/)
- [MITRE ATT&CK — T1552.001 Unsecured Credentials: Credentials In Files](https://attack.mitre.org/techniques/T1552/001/)
- [MITRE ATT&CK — T1078 Valid Accounts](https://attack.mitre.org/techniques/T1078/)

---
