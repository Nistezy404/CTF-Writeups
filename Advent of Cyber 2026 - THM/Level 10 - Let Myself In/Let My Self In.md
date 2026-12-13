# Writeup — Let Myself In (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Let Myself In](https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp) — Advent of Cyber 2026, Dia 10 |
| **Categoria** | SQL Injection / Authentication Bypass |
| **Ferramenta principal** | Navegador (payload manual no formulário de login) |
| **Host analisado** | Bank of Wareville — Portal Administrativo |
| **Ameaça identificada** | Bypass de autenticação via SQL Injection clássica no login |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | 2026-12-08 (segundo o log "GET Bandits: Operation Files") |

---

## 1. Contexto do incidente

Tudo começou com um e-mail: uma oferta boa demais para ser verdade, um sorteio de "dezembro inteiro pago, cortesia do chefe", caindo na caixa de entrada de toda Wareville ao mesmo tempo. A cidade inteira fez as malas e foi embora — **todo mundo, menos McSkidy**. Sozinha no seu SOC, ela vem rastreando há semanas o grupo por trás das invasões: os **GET Bandits**, hackers de aplicações web cujas táticas, horários e alvos favoritos ela já conhece de cor.

![TryHackMe - Contexto da missão e objetivos de aprendizagem](./images/History.png)

Um alerta no painel de McSkidy chama atenção: a assinatura dos Bandidos reapareceu, desta vez contra o **Bank of Wareville Admin Portal** — o mesmo golpe de sempre, um **bypass de autenticação** que passa direto pela tela de login sem senha válida. Pior: eles não só entraram, deixaram um estoque dos próprios arquivos no dashboard por trás do login. Se os arquivos dos Bandidos estão ali para quem quiser pegar, McSkidy vai entrar exatamente do mesmo jeito que eles — sem chave, sem senha.

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Navegador (formulário de login) | Injeção manual do payload SQL no campo de usuário |

---

## 3. Respostas das perguntas

### Pergunta 1 — Que tipo de vulnerabilidade permite a um atacante manipular queries SQL através de input do usuário?

A sala explica que o portal do banco constrói sua query de login concatenando diretamente o que o usuário digita, sem qualquer tratamento — uma falha clássica de **SQL Injection**, exatamente o tipo de ataque que os GET Bandits já usaram contra o sistema de registros do Town Hall e o portal de RH da TBFC:

![TryHackMe - Explicação da vulnerabilidade e consulta vulnerável concatenando input direto](./images/Vulnerability_SQLi.png)

```
query = "SELECT * FROM users WHERE
username = '" + username + "' AND password
= '" + password + "'"
cursor.execute(query)
```

> **Resposta:** `SQL Injection`

---

### Pergunta 2 — Qual é a flag exibida no dashboard admin após o bypass bem-sucedido do login?

Usando o payload clássico **`' OR 1=1 --`** no campo de usuário do formulário de login, a cláusula `WHERE` da query passa a ser sempre verdadeira, e o `--` comenta o restante da query original (incluindo a checagem de senha). O resultado é acesso imediato ao **Bank of Wareville Admin Dashboard**, sem qualquer senha válida:

![Navegador - Dashboard administrativo acessado via bypass, com a flag capturada](./images/Flag.png)

```
Access Granted: Bank of Wareville Admin Dashboard
Authentication bypassed! You're in, McSkidy.

Flag Captured
THM{SN34K3D_P45T_TH3_FR0NT_D00R}
```

O dashboard ainda expõe os **"GET Bandits: Operation Files"** — um log das invasões já realizadas pelo grupo, confirmando que o mesmo tipo de ataque já havia funcionado antes contra os Registros do Town Hall e o Portal de RH da TBFC, e que a tentativa contra o Bank of Wareville (2026-12-08) constava apenas como "Attempted" até a exploração feita nesta sala:

```
GET Bandits: Operation Files
DATE          TARGET              METHOD          STATUS
2026-12-03    Town Hall Records   SQLi (login)    Success
2026-12-05    TBFC HR Portal      SQLi (search)   Success
2026-12-08    Bank of Wareville   SQLi (login)    Attempted
```

> **Resposta:** `THM{SN34K3D_P45T_TH3_FR0NT_D00R}`

---

### Pergunta 3 — Que tipo de defesa de query SQL trata o input do usuário como dado em vez de código executável?

O próprio dashboard, na seção **"How to Fix This"**, compara lado a lado a query vulnerável com a versão segura, usando **parameterised queries** (também chamadas de *prepared statements*): o input do usuário é sempre tratado como **dado**, nunca como código SQL executável — o que faria o payload `' OR 1=1 --` ser armazenado como um nome de usuário estranho, e não executado como comando:

![TryHackMe - Comparação lado a lado entre query vulnerável e query segura com parameterised queries](./images/SQL_Defense.png)

```
VULNERABLE
query = "SELECT * FROM users WHERE
username = '" + username + "' AND password = '" + password + "'"
cursor.execute(query)

SECURE
query = "SELECT * FROM users WHERE
username = %s AND password = %s"
cursor.execute(query, (username, password))
```

> **Resposta:** `Parameterised Queries` (também aceito como *Prepared Statements*)

---

### Pergunta 4 — Em SQL, qual é o nome da sequência `--` que diz ao banco de dados para ignorar o resto da linha?

A mesma explicação do dashboard detalha o papel de cada parte do payload `' OR 1=1 --`: a aspa fecha a string do nome de usuário, `OR 1=1` força a condição a ser sempre verdadeira, e o `--` é um **comentário** SQL, que faz o banco de dados ignorar tudo que viria depois na linha — nesse caso, a checagem da senha:

![TryHackMe - Página de conclusão detalhando o payload e a sequência de comentário](./images/Comment.png)

```
McSkidy's ' OR 1=1 -- would just be stored as a very odd username, not
run as a command.
```

> **Resposta:** `Comment` (comentário SQL)

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. CONSTRUÇÃO INSEGURA DA QUERY (CWE-89)                                   │
│    └─ O login concatena username/password direto na query SQL:             │
│       "... WHERE username = '" + username + "' AND password = '" + ..."    │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. INJEÇÃO NO CAMPO DE LOGIN (T1190)                                       │
│    └─ Payload ' OR 1=1 -- inserido no campo username altera a              │
│       lógica da cláusula WHERE para sempre verdadeira                      │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. NEUTRALIZAÇÃO DO RESTANTE DA QUERY (T1027)                              │
│    └─ O comentário SQL -- descarta a checagem de senha que viria           │
│       em seguida na query original                                         │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. BYPASS DE AUTENTICAÇÃO (T1548 / Authentication Bypass)                  │
│    └─ O banco de dados retorna o primeiro usuário da tabela sem            │
│       exigir senha válida, concedendo acesso ao painel admin               │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. ACESSO AO DASHBOARD E COLETA DE INTELIGÊNCIA                            │
│    └─ Bank of Wareville Admin Dashboard libera a flag e expõe os           │
│       "GET Bandits: Operation Files", log dos ataques já realizados        │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Vulnerabilidade que manipula queries via input do usuário | `SQL Injection` |
| 2 | Flag do dashboard após o bypass do login | `THM{SN34K3D_P45T_TH3_FR0NT_D00R}` |
| 3 | Defesa que trata input como dado, não código | `Parameterised Queries` |
| 4 | Nome da sequência `--` que ignora o resto da linha | `Comment` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Portal afetado | Bank of Wareville — Admin Portal |
| Payload de bypass | `' OR 1=1 --` |
| Campo vulnerável | Campo de usuário (`username`) do formulário de login |
| Alvos anteriores do mesmo grupo | Town Hall Records (login), TBFC HR Portal (busca) |
| Flag | `THM{SN34K3D_P45T_TH3_FR0NT_D00R}` |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Exploit Public-Facing Application | T1190 | Payload `' OR 1=1 --` injetado no formulário de login público |
| Obfuscated Files or Information | T1027 | Uso do comentário SQL `--` para neutralizar o restante da query original |
| Valid Accounts | T1078 | Acesso obtido ao painel administrativo sem credenciais legítimas |

Classificação de vulnerabilidade de referência (fora do escopo direto do MITRE ATT&CK): **CWE-89 — SQL Injection**.

---

## 8. Referências

- [TryHackMe — Let Myself In](https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp)
- [TryHackMe — SQL Injection Introduction](https://tryhackme.com/room/sqlinjectionintro)
- [OWASP — SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [MITRE ATT&CK — T1190 Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/)
- [CWE-89 — SQL Injection](https://cwe.mitre.org/data/definitions/89.html)

---
