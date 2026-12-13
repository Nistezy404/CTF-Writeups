# Writeup — Next Door Neighbour (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Next Door Neighbour](https://tryhackme.com/room/idor-aoc2026-n8fbmwsa5v) — Advent of Cyber 2026, Dia 9 |
| **Categoria** | IDOR (Insecure Direct Object Reference) |
| **Ferramenta principal** | Navegador (manipulação direta da URL) |
| **Host analisado** | The Wareville Gazette — Subscriber Portal (`10.67.143.21`) |
| **Ameaça identificada** | Falta de verificação de autorização no parâmetro `user_id` do portal de assinantes |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | 09/12/2026 |

---

## 1. Contexto do incidente

McSkidy já sabe com quem está lidando: os **GET Bandits**, trabalhando endpoint por endpoint em cada site, com toda a cara de pau de sempre. A próxima pergunta é quanto estrago eles já causaram — e o portal de assinantes da Gazette é o que mais preocupa, já que milhares de moradores de Wareville têm conta ali, com nome, endereço e dados de pagamento. Em vez de esperar para descobrir o que os bandidos já fizeram, ela usa seu próprio login de assinante e tenta a primeira coisa que eles tentariam.

![TryHackMe - Contexto da missão "The Portal Has Been Busy"](./images/History.png)

A sala explica a teoria por trás da falha: toda vez que um site é consultado, duas perguntas diferentes deveriam ser respondidas — **autenticação** ("quem é você?", respondida pelo login) e **autorização** ("você tem permissão para ver isso especificamente?", que o site precisa checar a cada pedido). O portal da Gazette faz só a primeira checagem: confirma que você está logado como alguém, e então confia cegamente no número da URL para decidir o que mostrar. Como McSkidy resume: *"They checked my ticket. They never checked my face."*

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Navegador (barra de endereço) | Identificação e manipulação direta do parâmetro `user_id` |

---

## 3. Respostas das perguntas

### Pergunta 1 — Qual é o nome do parâmetro na barra de endereço que decide qual conta é exibida?

Ao logar no próprio perfil do portal de assinantes da Gazette, a URL exibida é `http://10.67.143.21/account.php?user_id=54`. O parâmetro **`user_id`** é o identificador numérico que o backend usa para decidir qual registro de conta mostrar — sem qualquer verificação adicional de que o número pertence à sessão logada:

![Navegador - URL do portal de assinantes com o parâmetro user_id em destaque](./images/Parameter_of_User.png)

```
http://10.67.143.21/account.php?user_id=54
```

> **Resposta:** `user_id`

---

### Pergunta 2 — Qual flag está guardada nas notas da conta do chefe de segurança?

Testando a teoria da sala, basta trocar o valor de `user_id` por um número baixo — como **`user_id=1`** — para que o portal exiba a conta de outro assinante, sem pedir nenhuma credencial adicional. O registro pertence a **Wendell Barlowe**, cuja assinatura é identificada como "Staff account, Head of Security":

![Navegador - Conta de Wendell Barlowe acessada via IDOR (user_id=1)](./images/Flag.png)

```
http://10.67.143.21/account.php?user_id=1

Wendell Barlowe
Subscriber reference 1
SUBSCRIPTION:        Staff account, Head of Security
EMAIL:                wendell.barlowe@gazette.thm
DELIVERY ADDRESS:     2 Quay Cottages, Wareville
MEMBER SINCE:         March 2004

PRIVATE ACCOUNT NOTES
Reminder to self: the pattern is the same in every case. Every household
that clicked had somebody named on our own staff page, and every one of
those emails quoted something the Gazette had already published itself.
Whoever is doing this read the town first and then wrote to it. I have
put that to the council twice now and been told both times not to alarm
anyone.

Portal recovery key: THM{n3v3r_ch3ck3d_th3_t1ck3t}
```

As notas privadas do próprio chefe de segurança expõem, além da flag, uma pista narrativa importante: o padrão de phishing de Wareville sempre citava alguém da própria página de equipe da Gazette e algo que o jornal já havia publicado — e Barlowe já havia alertado o conselho da cidade sobre isso duas vezes, sem receber atenção.

> **Resposta:** `THM{n3v3r_ch3ck3d_th3_t1ck3t}`

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. AUTENTICAÇÃO SEM AUTORIZAÇÃO (CWE-639)                                  │
│    └─ O portal da Gazette confirma apenas o login (quem é você), mas       │
│       nunca verifica se a conta logada pode ver o registro pedido          │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. IDENTIFICAÇÃO DO PARÂMETRO VULNERÁVEL (T1595.002)                       │
│    └─ A URL account.php?user_id=54 expõe um identificador numérico         │
│       sequencial que controla qual conta é exibida                         │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. EXPLORAÇÃO DO IDOR (T1190)                                              │
│    └─ Alterar user_id para um valor baixo (user_id=1) é suficiente         │
│       para acessar a conta de outro assinante sem qualquer autorização     │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. ACESSO A DADOS PRIVADOS DE TERCEIROS                                    │
│    └─ A conta exibida pertence a Wendell Barlowe, chefe de segurança       │
│       da Gazette, com e-mail, endereço e notas privadas visíveis           │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. VAZAMENTO DE SEGREDO NAS NOTAS DA CONTA                                 │
│    └─ As Private Account Notes do chefe de segurança expõem a              │
│       chave de recuperação do portal em texto puro                         │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Parâmetro da URL que decide a conta exibida | `user_id` |
| 2 | Flag nas notas da conta do chefe de segurança | `THM{n3v3r_ch3ck3d_th3_t1ck3t}` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Host | `10.67.143.21` — The Wareville Gazette, Subscriber Portal |
| Endpoint vulnerável | `/account.php?user_id=<N>` |
| Parâmetro vulnerável a IDOR | `user_id` |
| Conta exposta indevidamente | `user_id=1` — Wendell Barlowe, Head of Security |
| Dado sensível vazado | Chave de recuperação do portal (`THM{n3v3r_ch3ck3d_th3_t1ck3t}`) |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Active Scanning: Vulnerability Scanning | T1595.002 | Identificação do parâmetro numérico `user_id` manipulável na URL |
| Exploit Public-Facing Application | T1190 | Acesso não autorizado à conta de outro assinante alterando `user_id` |

Classificação de vulnerabilidade de referência (fora do escopo direto do MITRE ATT&CK): **CWE-639 — Authorization Bypass Through User-Controlled Key (IDOR)**.

---

## 8. Referências

- [TryHackMe — Next Door Neighbour](https://tryhackme.com/room/idor-aoc2026-n8fbmwsa5v)
- [MITRE ATT&CK — T1595.002 Active Scanning: Vulnerability Scanning](https://attack.mitre.org/techniques/T1595/002/)
- [MITRE ATT&CK — T1190 Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/)
- [CWE-639 — Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html)

---
