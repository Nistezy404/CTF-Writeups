# Writeup — Last Cookie Standing (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Last Cookie Standing](https://tryhackme.com/room/raceconditions-aoc2026-k7m4qz9x2p) — Advent of Cyber 2026, Dia 12 |
| **Categoria** | Web / Race Condition (DFIR aplicado a um portal de resposta a incidentes) |
| **Ferramenta principal** | Navegador com DevTools (aba Network) e a própria aplicação do laboratório |
| **Host/Alvo** | Wareville Incident Review Portal — `http://10.65.137.233` |
| **Ameaça** | Race condition no endpoint de emissão de tokens de investigação (`POST /api/reports/12/issue-token`) |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data** | 12/12/2026 |

---

## 1. Contexto do incidente

Durante a incidência natalina de Wareville, a McSkidy's SOC Hall monitora atividade dos GET Bandits contra os sistemas da cidade. Entre os alertas, um padrão se repete: tentativas de acesso que chegam a páginas administrativas e endpoints sensíveis. O portal de revisão de incidentes usa um classificador de IA para analisar cada relatório e recomendar se um **token de investigação** deve ser emitido. Pela regra de segurança, cada relatório deve gerar **um único token**.

Os registros do portal, no entanto, mostram um relatório que gerou vários tokens válidos. A IA não quebrou nenhum controle: a falha está no backend, que não garante a regra de um token por relatório quando chegam requisições simultâneas. Esse é o cenário clássico de **race condition**.

![Story - Contexto do incidente no Dia 12](./images/History.png)

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Navegador (aba Network do DevTools) | Inspeção das requisições e do método HTTP usado para emitir o token |
| Wareville Incident Review Portal | Análise do Report #12, do classificador de IA e do controle de tokens |
| Botão "Issue Investigation Token" | Disparo da emissão de token para observar o comportamento do backend |
| Painel "Token History" | Contagem de tokens gerados para o mesmo relatório |

---

## 3. Respostas das perguntas

### Pergunta 1 — Que tipo de vulnerabilidade pode acontecer quando várias requisições interagem com o mesmo recurso quase ao mesmo tempo?

A resposta é **race condition**. O enunciado descreve exatamente o caso em que requisições concorrentes atingem o mesmo recurso antes que o estado seja atualizado.

![Pergunta 1 - Vulnerabilidade de múltiplas requisições concorrentes](./images/Vulnerability_Multiple_Request_Interactive.png)

> **Resposta:** `Race condition`

---

### Pergunta 2 — O que torna uma race condition possível quando várias requisições chegam ao mesmo recurso antes de o backend atualizar seu estado?

A resposta é **Timing**. A janela entre a validação (a checagem de que o relatório ainda não tem token) e a atualização do estado (gravação do token) é o que permite que várias requisições passem pela mesma validação ao mesmo tempo.

![Pergunta 2 - Explicação sobre o que torna a race condition possível](./images/Whats_Make_Race_Condition_Possible.png)

> **Resposta:** `Timing`

---

### Pergunta 3 — Quantos tokens de investigação um relatório deve gerar?

A regra exibida no painel "Token Control" é **"One report should only generate one investigation token"**, e o comportamento esperado é "one report → one token". A resposta é **um**.

![Pergunta 3 - Regra de segurança: um relatório, um token](./images/Tokens_for_Report.png)

> **Resposta:** `One`

---

### Pergunta 4 — Qual método HTTP é usado para emitir o token?

Na aba Network do DevTools, a requisição de emissão aparece como `POST` para `http://10.65.137.233/api/reports/12/issue-token`, com status `200 OK`:

![Pergunta 4 - Método HTTP da requisição de emissão de token](./images/Method_to_Created.png)

```
POST http://10.65.137.233/api/reports/12/issue-token
Status: 200 OK
```

> **Resposta:** `POST`

---

### Pergunta 5 — O classificador de IA é a causa raiz dessa vulnerabilidade? (yea/nay)

A resposta é **nay (não)**. O próprio painel da IA informa que "This AI classifies risk only. The backend must enforce the one-token rule." e que "The AI recommends an action. It does not enforce security controls." O classificador apenas recomenda a ação, e quem deveria garantir a regra de um token por relatório é o backend. A falha vem da ausência de travamento e verificação atômica no backend.

![Pergunta 5 - Papel do classificador de IA na vulnerabilidade](./images/Ai_Classified.png)

> **Resposta:** `Nay`

---

### Pergunta 6 — Qual flag é revelada depois de gerar múltiplos tokens de investigação para o mesmo relatório?

Ao disparar "Issue Investigation Token" repetidas vezes no Report #12, o painel passa a mostrar "Duplicate tokens detected" e "Race condition detected: this report generated multiple tokens". Ao confirmar a falha, a tela "Investigation Complete" exibe a flag:

![Pergunta 6 - Flag revelada após a race condition ser confirmada](./images/Flag.png)

> **Resposta:** `THM{one_token_too_many}`

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. RELATÓRIO SUSPEITO RECEBIDO (Report #12)                                │
│    └─ 12 logins falhos de IP desconhecido contra /admin/reports,           │
│       às 03:14, marcados como Unprocessed antes da triagem                 │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. TRIAGEM PELO CLASSIFICADOR DE IA (apenas recomendação)                  │
│    └─ Risco High e recomendação "Issue investigation token".               │
│       A IA não aplica regra de segurança, apenas sugere a ação             │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. REQUISIÇÕES CONCORRENTES AO MESMO RECURSO (T1 race condition)           │
│    └─ Várias chamadas POST /api/reports/12/issue-token chegam ao           │
│       mesmo tempo e passam pela validação antes do estado mudar            │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. MÚLTIPLOS TOKENS EMITIDOS PARA UM ÚNICO RELATÓRIO                       │
│    └─ Painel marca "Duplicate tokens detected" e "SECURITY RULE            │
│       VIOLATED". O histórico exibe 10 tokens para o mesmo caso             │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. FLAG REVELADA AO CONFIRMAR A FALHA NO BACKEND                           │
│    └─ "Race condition confirmed" e FLAG THM{one_token_too_many}.           │
│       O laboratório é resetado após a confirmação                          │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Tipo de vulnerabilidade com requisições concorrentes | `Race condition` |
| 2 | O que torna a race condition possível | `Timing` |
| 3 | Tokens de investigação por relatório | `One` |
| 4 | Método HTTP de emissão do token | `POST` |
| 5 | O classificador de IA é a causa raiz? | `Nay` |
| 6 | Flag após gerar múltiplos tokens | `THM{one_token_too_many}` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Relatório | Report #12 — "Suspicious login activity detected" |
| Origem | Wareville Town Hall Portal, 12 logins falhos, IP desconhecido |
| Endpoint sensível | `/admin/reports` |
| Endpoint vulnerável | `POST /api/reports/12/issue-token` |
| Token emitido (exemplo) | `INV-12-FDZFAB` (risco da IA: High) |
| Indicador de falha | "Duplicate tokens detected" e 10 tokens no histórico do mesmo relatório |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Race Condition (CWE-362) | CWE-362 | Requisições concorrentes a `POST /api/reports/12/issue-token` geram vários tokens para o Report #12 |
| Business Logic Abuse | — | A regra de um token por relatório é quebrada pelo fluxo de emissão, não por bypass de autenticação |

> *Observação de evidência:* a sala não cita técnicas MITRE ATT&CK. O mapeamento usa a classificação de fraqueza CWE-362, que é a mais fiel ao laboratório. Não há ID de MITRE atribuído a race condition de lógica de negócio.

---

## 8. Referências

- [TryHackMe — Last Cookie Standing](https://tryhackme.com/room/raceconditions-aoc2026-k7m4qz9x2p)
- [CWE-362 — Concurrent Execution using Shared Resource with Improper Synchronization (Race Condition)](https://cwe.mitre.org/data/definitions/362.html)
- [OWASP — Race Conditions](https://owasp.org/www-community/vulnerabilities/Race_Conditions)

---
