# Writeup — Gone Phishing (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Gone Phishing](https://tryhackme.com/room/phishing-aoc2026-o2380uhfet) — Advent of Cyber 2026, Dia 3 |
| **Categoria** | Phishing Analysis / Security Awareness |
| **Ferramenta principal** | Caixa de entrada simulada de Wareville (simulador de classificação de e-mails) |
| **Organização afetada** | TBFC (sede em `wareville.thm`) |
| **Ameaça identificada** | E-mail de phishing personalizado: "A Fully Paid December Off!" |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | 01/12/2026 (conforme a história da sala) |

---

## 1. Contexto do incidente

McSkidy acorda em 1º de dezembro e encontra Wareville vazia: sem carros, sem vizinhos, sem luzes nas casas. Em seguida, os monitores do SOC da **TBFC** acendem com o mesmo alerta, com tráfego malicioso atingindo os sistemas da cidade. A explicação estava na caixa de entrada de todos no dia anterior: um e-mail personalizado oferecendo **um dezembro inteiro de folga remunerada**. Todos os moradores acreditaram e foram embora, menos McSkidy. Não houve invasão técnica, apenas uma mensagem em que uma cidade inteira confiou.

![TryHackMe - História do Dia 3](./images/History.png)

Na tarefa final (*The Verdict*), o analista assume a cadeira de McSkidy e classifica, um a um, os e-mails da caixa de entrada como **Phishing** ou **Legitimate**. Para cada mensagem, aplica as cinco verificações treinadas na tarefa anterior:

1. **Remetente:** ler o endereço real, não o nome amigável.
2. **Link:** passar o mouse e ver o destino verdadeiro.
3. **Saudação:** genérica ("Dear Customer") ou personalizada?
4. **Urgência:** prazo curto ou ameaça de bloqueio?
5. **Oferta:** boa demais para ser verdade?

A sala também lembra que **nem tudo é armadilha**: uma mensagem legítima pode alarmar e pedir ação rápida, e um phishing pode ter gramática perfeita. O que pesa são o remetente e o destino do link, não o tom.

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Caixa de entrada de Wareville (View Site) | Ler cada e-mail, inspecionar o link e classificar como *Phishing* ou *Legitimate* |

---

## 3. Respostas das perguntas

### Pergunta 1 — Flag revelada pela caixa de entrada ao atingir a pontuação mínima

A caixa de entrada tem **11 e-mails por partida**, e cada um deve ser classificado. A ordem e a seleção das mensagens mudam entre tentativas, e os prints abaixo vêm de mais de uma partida (13 e-mails distintos). Com duas vidas (corações) no topo, a classificação foi concluída sem perder nenhuma. Ao terminar, a caixa de entrada exibiu a tela *You Held The Line* com a flag:

![Inbox - Tela You Held The Line com a flag](./images/Flag.png)

> **Resposta:** `THM{wareville_mcskidy_last_line_of_defense}`

**Análise dos e-mails**

*Phishing (10 e-mails):*

**1. TBFC Cloud Drive — "Upgrade to 250GB Storage Today"** — saudação genérica ("Dear Customer"), oferta com desconto por tempo limitado e botão *Upgrade My Storage*. O destino do link não aparece no print.

![E-mail - Upgrade to 250GB Storage](./images/Phishing_1.png)

**2. Wareville Parcel Post — "Your Order Has Shipped, Track Your Package"** — não houve compra, e o link vai para `parcel-post-updates.info`, domínio externo que não pertence à cidade.

![E-mail - Wareville Parcel Post](./images/Phishing_2.png)

**3. TBFC Cloud Drive Billing — "We Spotted Unusual Activity on Your TBFC Cloud Account"** — combina alarme falso e urgência ("discount expires: tonight", suspensão e perda de arquivos), com link para `cloud-tbfc-renew.info`.

![E-mail - TBFC Cloud Drive Billing](./images/Phishing_3.png)

**4. TBFC Employee Perks — "Final Reminder: Claim Your Free Dash Cam Today"** — brinde gratuito com prazo ("offer closes at midnight") e link para `perks-giveaway-now.com`.

![E-mail - TBFC Employee Perks](./images/Phishing_5.png)

**5. TBFC Rewards — "You've Won! Claim Your TBFC Rewards Seasonal Bundle"** — prêmio de US$ 250 "sorteado", janela de 48 horas e link para `giftclaim-portal.biz`.

![E-mail - TBFC Rewards](./images/Phishing_6.png)

**6. TBFC IT Security — "Unusual Sign-In Detected on Your Account"** — alerta de segurança com link para `wareville-secure-alerts.net`, que não é o domínio da empresa (`wareville.thm`). O parâmetro `acct=mcskidy` mostra que a mensagem foi montada para a vítima.

![E-mail - TBFC IT Security](./images/Phishing_7.png)

**7. TBFC Perks Membership — "Your TBFC Perks Membership Has Been Suspended"** — pede pagamento de US$ 1,99 em `tbfc-perks-reactivate.net`, domínio de cobrança fora da empresa.

![E-mail - TBFC Perks Membership](./images/Phishing_8.png)

**8. TBFC Helpdesk — "System Maintenance Notice: Your Account Will Be Suspended"** — saudação genérica ("Dear User"), ameaça de suspensão "tonight" e link para `tbfc-helpdesk-support.com`.

![E-mail - TBFC Helpdesk](./images/Phishing_9.png)

**9. Priya Nadar — "Re: Invoice Follow-Up"** — pressão para aprovar uma fatura ("the client is waiting"), com link para `wareville-finance-team.net`. O texto destacado mostra o pedido de ação imediata. O endereço real do remetente não aparece no print.

![E-mail - Priya Nadar, Invoice Follow-Up](./images/Phishing_11.png)

**10. Wareville Townhall — "You've Earned It: A Fully Paid December Off!"** — é a isca da história. A saudação é personalizada ("Dear McSkidy"), mas a oferta é boa demais, há prazo ("before this Friday") e o link aponta para `tbfc-holiday-2026.thm`, domínio parecido com o da cidade, mas diferente de `wareville.thm`.

![E-mail - Wareville Townhall](./images/Phishing_12.png)

*Legítimos (3 e-mails):*

**11. Sam Whitfield — "Quick one, can we move our 2pm?"** — pedido comum de reagendamento, sem link, sem urgência artificial e sem oferta.

![E-mail - Sam Whitfield](./images/Legitimate_4.png)

**12. TBFC Human Resources — "2027 Benefits Enrollment Is Now Open"** — aviso de rotina, sem pressão, com link para `wareville.thm/hr/benefits`, no domínio da empresa.

![E-mail - TBFC Human Resources](./images/Legitimate_8.png)

**13. Alicia Moreno — "Invite: 1:1 Catch-Up, Thursday 10am"** — convite de reunião habitual, com link para `wareville.thm/calendar/invite/2214`, também no domínio da empresa.

![E-mail - Alicia Moreno](./images/Legitimate_10.png)

> *Observação de evidência:* o veredito que o simulador mostra após cada resposta não aparece nos prints. As classificações acima seguem os critérios da sala e batem com a conclusão da partida (flag liberada, sem perda de corações). O endereço real do remetente não aparece nos prints, então a análise do remetente se apoia nos domínios dos links.

---

### Pergunta 2 — Salas recomendadas para aprender mais sobre phishing

A segunda pergunta não pede resposta digitada: é uma recomendação de leitura, marcada como concluída ao clicar em *Correct Answer*. As salas sugeridas são:

- [Phishing Basics](https://tryhackme.com/room/phishingbasics)
- [Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe)
- [Phishing Emails in Action](https://tryhackme.com/room/phishingemails2rytmuv)

> **Resposta:** não se aplica (apenas confirmar a leitura)

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. ENTREGA (T1566.002)                                                     │
│    └─ E-mail personalizado a cada morador: "You've Earned It: A Fully Paid │
│       December Off!", com link para tbfc-holiday-2026.thm/confirm          │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. EXECUÇÃO PELO USUÁRIO (T1204.001)                                       │
│    └─ Os moradores acreditam na oferta, clicam e fazem o que o e-mail pede │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. IMPACTO                                                                 │
│    └─ Todos saem da cidade na mesma noite; o SOC da TBFC fica com uma só   │
│       analista (McSkidy), diante de tráfego malicioso nos sistemas         │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. RESPOSTA DA ANALISTA                                                    │
│    └─ Aplicação das cinco verificações em cada e-mail da caixa de          │
│       entrada, classificando como phishing ou legítimo                     │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Flag da caixa de entrada | `THM{wareville_mcskidy_last_line_of_defense}` |
| 2 | Salas recomendadas | Não se aplica (apenas leitura) |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Domínio | `tbfc-holiday-2026.thm` (isca do dezembro remunerado) |
| Domínio | `cloud-tbfc-renew.info` |
| Domínio | `parcel-post-updates.info` |
| Domínio | `perks-giveaway-now.com` |
| Domínio | `giftclaim-portal.biz` |
| Domínio | `wareville-secure-alerts.net` |
| Domínio | `tbfc-perks-reactivate.net` |
| Domínio | `tbfc-helpdesk-support.com` |
| Domínio | `wareville-finance-team.net` |
| Domínio legítimo (referência) | `wareville.thm` |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Phishing: Spearphishing Link | T1566.002 | E-mails com botões que levam a domínios externos, personalizados com o nome da vítima |
| User Execution: Malicious Link | T1204.001 | Os moradores clicaram e seguiram o que o e-mail pedia |
| Impersonation | T1656 | Mensagens se passando por TBFC IT, RH, Helpdesk, Parcel Post e colegas |
| Acquire Infrastructure: Domains | T1583.001 | Domínios parecidos com os da empresa (inferido) |

---

## 8. Referências

- [TryHackMe — Gone Phishing](https://tryhackme.com/room/phishing-aoc2026-o2380uhfet)
- [TryHackMe — Phishing Basics](https://tryhackme.com/room/phishingbasics)
- [TryHackMe — Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe)
- [TryHackMe — Phishing Emails in Action](https://tryhackme.com/room/phishingemails2rytmuv)
- [MITRE ATT&CK — T1566.002 Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/)
- [MITRE ATT&CK — T1204.001 Malicious Link](https://attack.mitre.org/techniques/T1204/001/)
- [MITRE ATT&CK — T1656 Impersonation](https://attack.mitre.org/techniques/T1656/)

---
