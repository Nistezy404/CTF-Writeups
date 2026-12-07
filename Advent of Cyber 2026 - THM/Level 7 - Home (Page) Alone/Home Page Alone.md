# Writeup — Home (Page) Alone (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Home (Page) Alone](https://tryhackme.com/room/webbasics-aoc2026-hap1rzb4an) — Advent of Cyber 2026, Dia 7 |
| **Categoria** | Fundamentos Web (HTML/CSS/JS, DNS e HTTP) |
| **Ferramenta principal** | Simulador interativo "How Websites Really Work" (The Site / The Code / The Request) |
| **Host/Domínio analisado** | `tbfc-holiday-2026.thm` → `10.10.87.42` |
| **Ameaça identificada** | Página de phishing ("TBFC Holiday Gift Portal") coletando credenciais via formulário HTML |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | Não se aplica (sala conceitual sobre fundamentos web) |

---

## 1. Contexto do incidente

Sozinha em uma Wareville vazia, McSkidy não está disposta a entrar em pânico. Na semana anterior (Dia 6), ela usou um LLM para investigar o e-mail que mandou toda a cidade de férias. Agora é hora de focar na **URL suspeita** escondida nesse e-mail: desmontando-a e entendendo como o site realmente funciona, o grupo pretende descobrir quem estava por trás do phishing.

![TryHackMe - Introdução da sala e configuração do ambiente](./images/History.png)

A sala explora, por meio de um simulador interativo com várias abas (**The Site**, **The Code**, **What the victim sees**, **What the developer sees**, **The Request**), os blocos fundamentais de uma página web — HTML, CSS e JavaScript — e depois a requisição HTTP real por trás do clique da vítima.

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Aba **The Site** | Visualização da página de phishing como a vítima a vê |
| Aba **The Code** | Leitura do HTML/CSS por trás da página, incluindo o formulário malicioso |
| Aba **The Request** | Análise da requisição/resposta HTTP real (DNS, headers, status code) |

---

## 3. Respostas das perguntas

### Pergunta 1 — Qual linguagem define a estrutura das páginas web e usa tags como `<p>`?

A aba **The Code** mostra o documento completo da página falsa "TBFC Holiday Gift Portal", estruturado com tags como `<html>`, `<head>`, `<body>`, `<form>` e `<p>` — a linguagem de marcação que define a estrutura de qualquer página web:

![The Code - Estrutura HTML da página de phishing](./images/Language_use_P.png)

```
<!DOCTYPE html>
<html>
  <head>
    <title>TBFC Holiday Gift Portal</title>
    ...
  </head>
  <body>
    <img src="https://tryhackme.com/img/favicon.png" width="100px">
    <h2>Welcome to Wareville!</h2>
    <p>
    This town is home to the places that keep the Christmas running:
    the town hall, harbour, power grid, TBFC office, and more.
    </p>
  </body>
</html>
```

> **Resposta:** `HTML`

---

### Pergunta 2 — No site de demonstração (View Site → The Code — What the developer sees), qual é o valor hexadecimal do plano de fundo da página?

Ainda na aba **The Code**, o bloco `<style>` embutido no `<head>` define as cores do portal falso, inclusive a cor de fundo (`background`) usada para deixar a página com cara de portal profissional de RH:

![The Code - Bloco CSS com a cor de fundo da página](./images/Background_Hex.png)

```
<style>
  body   { background: #fdf6e3; font-family: Arial; }
  h1     { color: #1a4731; }
  button { background: #c9a84c; color: #1a4731; }
</style>
```

> **Resposta:** `#fdf6e3`

---

### Pergunta 3 — Qual linguagem pode ser usada para animação e interatividade na página web?

A sala explica que, sem **JavaScript**, sites seriam estáticos — sem animações, pop-ups, sons ou notificações. A página de phishing analisada não precisa de JavaScript para funcionar, mas é essa linguagem que dá interatividade a sites modernos como o próprio TryHackMe:

![The Code - Explicação sobre o papel do JavaScript na interatividade](./images/Langague_use_to_Animate.png)

```
JavaScript is at the core of modern websites. Without it, sites are
static: no animations, no pop-ups, no sounds and notifications, no
interactivity. A simple phishing page like the one you just saw doesn't
need JavaScript, but complex apps like TryHackMe can't function without it.
```

> **Resposta:** `JavaScript`

---

### Pergunta 4 — Qual é o endereço IP do domínio malicioso `tbfc-holiday-2026.thm`?

Na aba **The Request**, o diagrama de **DNS Lookup** mostra o processo completo: o navegador pergunta ao resolvedor DNS pelo endereço de `tbfc-holiday-2026.thm`, e o resolvedor responde com o IP do servidor malicioso, usado em seguida para a conexão HTTP real:

![The Request - DNS Lookup resolvendo o domínio malicioso](./images/The_IP_of_Doamin.png)

```
DNS LOOKUP
Your browser  → DNS resolver : "what is the address for tbfc-holiday-2026.thm"
DNS resolver  → Your browser : replies with the server's IP address 10.10.87.42
Your browser  → Web server   : connects to that IP and requests the page
                                https://10.10.87.42
```

> **Resposta:** `10.10.87.42`

---

### Pergunta 5 — Qual cabeçalho User-Agent o navegador forneceu?

Ainda na requisição HTTP real capturada em **The Request**, o cabeçalho `User-Agent` enviado pelo navegador ao solicitar a página `/confirm` identifica o cliente usado para acessar o portal falso:

![The Request - Cabeçalho User-Agent na requisição HTTP](./images/User_Agent.png)

```
REQUEST — browser → server
GET /confirm HTTP/1.1
Host: tbfc-holiday-2026.thm
User-Agent: Mozilla/5.0
Accept: text/html
```

> **Resposta:** `Mozilla/5.0`

---

### Pergunta 6 — E qual código de status o servidor web retornou?

Na resposta do servidor à mesma requisição, o código de status HTTP confirma que a página de phishing foi entregue com sucesso, como qualquer site legítimo:

![The Request - Resposta HTTP com o código de status do servidor](./images/Status_Code.png)

```
RESPONSE — server → browser
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1842
Set-Cookie: session=abc123; HttpOnly
```

> **Resposta:** `200`

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. RESOLUÇÃO DNS (T1071.004 / reconhecimento passivo)                      │
│    └─ O domínio malicioso tbfc-holiday-2026.thm é resolvido para o IP      │
│       10.10.87.42 antes de qualquer conexão ser estabelecida               │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. REQUISIÇÃO HTTP (T1071.001)                                             │
│    └─ GET /confirm HTTP/1.1, Host: tbfc-holiday-2026.thm,                  │
│       User-Agent: Mozilla/5.0 — navegador solicita a página de phishing    │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. RESPOSTA DO SERVIDOR MALICIOSO                                          │
│    └─ HTTP/1.1 200 OK — a página falsa "TBFC Holiday Gift Portal"          │
│       (HTML + CSS) é entregue normalmente, como qualquer site legítimo     │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. ENGENHARIA SOCIAL NO FORMULÁRIO (T1598 / T1056.003)                     │
│    └─ O formulário HTML coleta nome, ferramentas usadas e, de forma        │
│       indevida, a senha do sistema da vítima via <input type="password">   │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. EXFILTRAÇÃO VIA POST                                                    │
│    └─ Ao clicar em "Claim My Gift", o método POST envia todos os           │
│       dados preenchidos diretamente para o servidor do atacante            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Linguagem que define a estrutura das páginas (tags `<p>`) | `HTML` |
| 2 | Valor hexadecimal do fundo da página | `#fdf6e3` |
| 3 | Linguagem para animação/interatividade | `JavaScript` |
| 4 | IP do domínio malicioso `tbfc-holiday-2026.thm` | `10.10.87.42` |
| 5 | Cabeçalho User-Agent do navegador | `Mozilla/5.0` |
| 6 | Código de status retornado pelo servidor | `200` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Domínio de phishing | `tbfc-holiday-2026.thm` |
| Endereço IP | `10.10.87.42` |
| Página falsa | "TBFC Holiday Gift Portal" — formulário em `/confirm` (método `POST`, ação `/submit`) |
| Campo malicioso no formulário | `<input type="password">` solicitando a senha real do sistema da vítima |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Phishing | T1566 | Página falsa "TBFC Holiday Gift Portal" hospedada em domínio typosquatted |
| Gather Victim Identity Information | T1589 | Formulário coletando nome, time/departamento e ferramentas usadas |
| Input Capture: Web Portal Capture | T1056.003 | Campo `type="password"` pedindo a senha real do sistema sob pretexto de "verificação de conta" |
| Application Layer Protocol: Web Protocols | T1071.001 | Requisição/resposta HTTP padrão (GET /confirm, POST /submit) usada para servir e capturar dados |

---

## 8. Referências

- [TryHackMe — Home (Page) Alone](https://tryhackme.com/room/webbasics-aoc2026-hap1rzb4an)
- [MITRE ATT&CK — T1566 Phishing](https://attack.mitre.org/techniques/T1566/)
- [MITRE ATT&CK — T1589 Gather Victim Identity Information](https://attack.mitre.org/techniques/T1589/)
- [MITRE ATT&CK — T1056.003 Input Capture: Web Portal Capture](https://attack.mitre.org/techniques/T1056/003/)
- [MITRE ATT&CK — T1071.001 Application Layer Protocol: Web Protocols](https://attack.mitre.org/techniques/T1071/001/)

---
