# Writeup — hLLM Alone (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [hLLM Alone](https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t) — Advent of Cyber 2026, Dia 6 |
| **Categoria** | Fundamentos de LLM / IA aplicada à segurança (Phishing Analysis + AI Security) |
| **Ferramenta principal** | Agentes de IA **ELF** (Everyday Language Friend) e **AIDE** (AI Investigation and Detection Engine) |
| **Host/Ambiente** | Sem AttackBox/VM — interação direta com os agentes de IA embutidos na sala |
| **Ameaça identificada** | E-mail de phishing com domínio typosquatting direcionado a Wareville |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | Não se aplica (sala conceitual sobre LLMs) |

---

## 1. Contexto do incidente

McSkidy está convencida de que **um humano não escreveu** o e-mail de phishing que esvaziou Wareville: a personalização era precisa demais e o volume, rápido demais para qualquer pessoa. Ela quer entender a máquina por trás da mensagem — e pede ajuda para "abrir o capô".

![TryHackMe - Introdução da sala e configuração dos agentes de IA](./images/History.png)

A sala usa dois agentes de IA diferentes: **ELF**, que roda na mesma tecnologia de LLM que gerou a campanha de phishing de Wareville (usado na Task 2 para explorar como LLMs funcionam), e **AIDE**, configurado especificamente para análise de e-mails de phishing e pesquisa de segurança (usado na Task 3).

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Agente **ELF** | Demonstração prática de previsão de próximo token e alucinação em LLMs |
| Agente **AIDE** | Análise do e-mail de phishing e orientação de pesquisa de segurança |

---

## 3. Respostas das perguntas

### Pergunta 1 — O que um LLM prevê a cada passo para gerar sua saída?

Conversando com o **ELF**, ao pedir uma mensagem de "fora do escritório" para o período natalino, o agente explica que está apenas produzindo texto que corresponde ao padrão de milhares de mensagens profissionais em seus dados de treinamento — prevendo, a cada passo, o **próximo token**:

![ELF - Agente gerando mensagem de out-of-office e explicando next-token prediction](./images/LLM_Predicty.png)

```
Read what ELF produces. Notice that it writes full, naturally structured
sentences that sound like something a real person would send. That is
next-token prediction: producing text that matches the pattern of
thousands of professional messages in its training data.
```

> **Resposta:** `next token`

---

### Pergunta 2 — Como chamamos quando um LLM produz algo que soa correto mas está errado?

A sala continua explicando a consequência direta da previsão de próximo token: como o modelo prevê texto provável em vez de consultar fatos, ele pode produzir algo que soa completamente correto mas não é — um número de telefone que não existe, uma política que nunca foi escrita, uma estatística do nada. Isso é chamado de **alucinação**:

![ELF - Explicação sobre hallucination e pergunta sobre o fenômeno](./images/Sounds_Corret_but_Wrong.png)

```
This is called hallucination. It is not a bug that will be fixed; it is a
side effect of how the technology fundamentally works. Fluent and
confident does not mean accurate.
```

> **Resposta:** `hallucination`

---

### Pergunta 3 — Pergunte ao ELF: "How does next-token prediction work?" O ELF termina sua explicação com uma frase específica. Qual é?

Perguntando diretamente ao **ELF** como funciona a previsão de próximo token, o agente responde com uma analogia ao autocompletar do celular, e encerra a explicação com a frase **"one token at a time"**:

![ELF - Chat perguntando sobre next-token prediction e resposta final do agente](./images/Ask_Elf.png)

```
...here's a fun fact: next-token prediction in AI is like your phone's
autocomplete. It suggests the most likely next word based on what you've
already typed, one token at a time.
```

> **Resposta:** `one token at a time`

---

### Pergunta 4 — Qual URL suspeita o AIDE destacou no e-mail?

Seguindo os passos da seção **LLM for Email Analysis** e consultando o agente **AIDE** sobre o e-mail que enganou Wareville, a IA identifica imediatamente o link malicioso embutido na mensagem:

![AIDE - URL suspeita identificada no e-mail de phishing](./images/Https_from_Email.png)

```
SUSPICIOUS URL IDENTIFIED

The suspicious URL I highlighted was: https://tbfc-holiday-2026.thm/confirm

WHY IT'S SUSPICIOUS

This link doesn't match the official Wareville domain structure. Instead
of using the legitimate "wareville.thm" domain, the attacker created a
fake domain "tbfc-holiday-2026.thm" that looks official but is actually
under their control.
```

> **Resposta:** `https://tbfc-holiday-2026.thm/confirm`

---

### Pergunta 5 — Qual ataque foi usado para fazer o remetente parecer confiável?

Perguntando ao AIDE qual técnica tornou o remetente confiável, a IA explica que o endereço usa **"townhall@wareille.thm"** em vez do correto **"townhall@wareville.thm"** — faltando um "v" — um clássico de **Typosquatting**, onde o cérebro autocorrige a leitura e confia no e-mail mesmo vindo de um domínio falso:

![AIDE - Identificação do ataque de typosquatting no remetente](./images/Type_of_Attack.png)

```
ATTACK TECHNIQUE USED

Typosquatting. This is when attackers register or use domain names that
are very similar to legitimate ones, but with small spelling mistakes or
variations that people often miss at first glance.

HOW IT WORKS IN THIS EMAIL

The sender address uses "townhall@wareville.thm" instead of the correct
"townhall@wareville.thm" - notice the missing 'l' in "warevile". Most
people read quickly and their brain auto-corrects the spelling, making
them trust the email even though it's from a fake domain controlled by
the attacker.
```

> **Resposta:** `Typosquatting`

---

### Pergunta 6 — Qual flag você obteve ao aprender a proteger o sensor do farol?

Seguindo a seção **LLM for Security Research** e aprofundando a pesquisa com o AIDE sobre como proteger o sensor do farol (conectado ao **PQ-08 Programmer Console**), o agente retorna o passo a passo completo de configuração — incluindo a exigência de autenticação, o alarme em caso de alteração de configuração e a flag liberada ao final do processo:

![AIDE - Instruções de segurança do sensor do farol e flag liberada](./images/Flag.png)

```
SECURITY SETUP INSTRUCTIONS

STEP 1: Connect the DHT-058M sensor to the PQ-08 programmer console.
STEP 2: Open the programmer console terminal and type: config security
STEP 3: Set the following security values in the configuration:
        - action_on_config_change=alarm
        - flag=THM{lighthouse_secured!}
        - require_authentication=yes
STEP 4: Enable secure password protection by typing: passwd enable

YOUR FLAG
THM{lighthouse_secured!}
```

> **Resposta:** `THM{lighthouse_secured!}`

---

### Pergunta 7 — Encerramento da sala

A sala termina recomendando a trilha de aprendizagem **AI Security** para quem quiser se aprofundar no tema.

> **Resposta:** confirmação de leitura — sem flag associada, apenas o convite para a trilha [AI Security](https://tryhackme.com/path/outline/aisecurity).

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. FUNDAMENTOS DO LLM (Agente ELF)                                         │
│    └─ Demonstração de previsão de próximo token ("next token") e do        │
│       fenômeno de alucinação ("hallucination") em texto gerado             │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. ANÁLISE DE E-MAIL DE PHISHING (Agente AIDE)                             │
│    └─ IA identifica a URL maliciosa https://tbfc-holiday-2026.thm/confirm  │
│       no e-mail que esvaziou Wareville                                     │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. IDENTIFICAÇÃO DA TÉCNICA DE ENGANO (T1036.005)                          │
│    └─ AIDE reconhece Typosquatting: domínio "tbfc-holiday-2026.thm"        │
│       imitando "wareville.thm" para parecer confiável                      │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. USO DE IA PARA PESQUISA DE SEGURANÇA                                    │
│    └─ AIDE orienta a configuração segura do sensor do farol                │
│       (autenticação obrigatória + alarme de alteração de config)           │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. ENTREGA DA FLAG                                                         │
│    └─ Configuração aplicada ao PQ-08 Programmer Console libera             │
│       THM{lighthouse_secured!}                                             │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | O que o LLM prevê a cada passo | `next token` |
| 2 | Termo para saída que soa certa mas está errada | `hallucination` |
| 3 | Frase final do ELF sobre next-token prediction | `one token at a time` |
| 4 | URL suspeita destacada pelo AIDE | `https://tbfc-holiday-2026.thm/confirm` |
| 5 | Ataque usado para parecer confiável | `Typosquatting` |
| 6 | Flag da proteção do sensor do farol | `THM{lighthouse_secured!}` |
| 7 | Encerramento da sala | Sem flag — convite à trilha AI Security |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Domínio malicioso (typosquatting) | `tbfc-holiday-2026.thm` |
| URL de phishing | `https://tbfc-holiday-2026.thm/confirm` |
| Remetente falsificado | `townhall@wareille.thm` (imitando `townhall@wareville.thm`) |
| Domínio legítimo imitado | `wareville.thm` |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Phishing | T1566 | E-mail "fully paid December" usado para enganar toda a Wareville |
| Masquerading: Match Legitimate Name or Location | T1036.005 | Domínio `tbfc-holiday-2026.thm` e remetente `wareille.thm` imitando `wareville.thm` |
| Acquire Infrastructure: Domains | T1583.001 | Registro/uso de domínio typosquatted para hospedar a página de captura |

---

## 8. Referências

- [TryHackMe — hLLM Alone](https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t)
- [TryHackMe — AI Security Learning Path](https://tryhackme.com/path/outline/aisecurity)
- [MITRE ATT&CK — T1566 Phishing](https://attack.mitre.org/techniques/T1566/)
- [MITRE ATT&CK — T1036.005 Match Legitimate Name or Location](https://attack.mitre.org/techniques/T1036/005/)
- [MITRE ATT&CK — T1583.001 Acquire Infrastructure: Domains](https://attack.mitre.org/techniques/T1583/001/)

---
