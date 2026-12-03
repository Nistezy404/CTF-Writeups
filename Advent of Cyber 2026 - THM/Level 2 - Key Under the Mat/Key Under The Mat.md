# Writeup — Key Under the Mat (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Key Under the Mat](https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12) — Advent of Cyber 2026, Dia 2 |
| **Categoria** | Password Security / Security Awareness |
| **Ferramenta principal** | **PassSec**, jogo interativo estático da sala (3 desafios) |
| **Sistema comprometido** | SleighTrack (sistema de rastreamento de presentes de Wareville) |
| **Ameaça identificada** | Acesso não autorizado por senhas fracas (`snowflake123`, `santa`, `wareville1`) |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | Não informada na sala |

---

## 1. Contexto do incidente

O painel do SOC de McSkidy piscava sem parar desde o amanhecer. Entre dezenas de alertas, um confirmava **acesso não autorizado ao SleighTrack**: alguém entrou em várias contas de elfos e adulterou rotas de entrega de três regiões. A investigação mostrou o ponto em comum: **senhas terríveis**. A senha do Elf Frosty era `snowflake123`, a do Elf Jingle era `santa` e a do Elf Tinsel era `wareville1`. Com o incidente contido, o objetivo é entender por que essas senhas falharam e o que torna uma senha forte, antes de preparar treinamentos para os elfos.

![TryHackMe - Cenário do Dia 2](./images/History.png)

Para isso, o Elf Robin criou o **PassSec**, um jogo com três missões. Cada uma entrega uma flag ao ser concluída.

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| PassSec (site estático da sala) | Executar as três missões: classificar senhas, adivinhar senhas a partir de perfis públicos e entender o papel do MFA |

---

## 3. Respostas das perguntas

### Pergunta 1 — Flag do desafio `The Break-In`

O desafio apresenta 20 senhas, e para cada uma é preciso dizer se ela **sobrevive** (*Survives*) ou é **quebrada** (*Cracked*) por uma checklist de ataque. O resultado foi **18/20**:

![PassSec - Resultado 18/20 em The Break-In](./images/The_Break-In_Result.png)

Exemplos do critério mostrado pelo jogo:

```
elephant           → Cracked   (palavra comum de dicionário)
Soccer2019         → Cracked   (palavra + ano)
P@ssword           → Cracked   (troca de símbolos previsível)
123456             → Cracked   (lista de senhas mais usadas)
xhqzvupmertbn      → Survives  (longa e aleatória)
velvet cactus harbor plum → Survives  (frase longa de palavras sem relação)
```

Dois itens foram errados. `kX9!q` foi marcada como *Survives*, mas é curta demais e cai por força bruta (*Cracked*). `zpmvqxutbnhskcw` foi marcada como *Cracked*, mas o tamanho sozinho a faz sobreviver (*Survives*). Conclusão: **comprimento e aleatoriedade pesam mais que símbolos**.

Ao concluir, o jogo exibe a flag:

![PassSec - Flag de The Break-In](./images/Flag_The_Break-In.png)

> **Resposta:** `THM{Ch3ckl1st_B34ts_H4ck3rs}`

---

### Pergunta 2 — Flag do desafio `The Stalker's Notebook`

Nesta missão o jogador age como o atacante: dados três perfis públicos de redes sociais, deve adivinhar a senha de cada um em até 5 tentativas, usando as pistas publicadas pela própria vítima.

**Perfil 1 — Elf Jake T.** Os posts citam o carro *Bessie* ("Meet Bessie, my new Mustang") e a formatura em 2015 ("Class of 2015"):

![PassSec - Perfil de Elf Jake T., senha Bessie2015](./images/1_Stalkers.png)

**Perfil 2 — Elf Priya K.** Os posts citam o gato *Milo* e os 7 anos de casamento, com 2019 como "o melhor ano":

![PassSec - Perfil de Elf Priya K., senha milo2019](./images/2_Stalkers.png)

**Perfil 3 — Elf Tom R.** A senha combina o próprio nome e o ano do campeonato estadual de 2011. Foram usadas as 5 tentativas erradas (`coffee2011`, `Champs2011`, `StateChamps2011`, `Champions2011`, `Gaming2011`) antes de o jogo revelar a resposta:

![PassSec - Perfil de Elf Tom R., senha Tom2011](./images/3_Stalkers.png)

```
Jake  → Bessie2015  (nome do carro + ano de formatura)   — acerto
Priya → milo2019    (nome do gato + ano de casamento)    — acerto
Tom   → Tom2011     (próprio nome + ano do campeonato)   — não acertou; revelada ao esgotar as tentativas
Placar final: 2/3
```

A flag foi exibida ao final da missão:

![PassSec - Flag de The Stalker's Notebook](./images/Flag_The_Stalkers_Notebook.png)

> **Resposta:** `THM{Y0ur_P0st5_4r3_Clu35}`

---

### Pergunta 3 — Flag do desafio `The Spare Key`

O terceiro cartucho do PassSec está marcado como *CLEARED*, com a flag exibida na tela principal do jogo. Os prints enviados mostram apenas esse resultado final, sem as etapas da missão. A flag foi copiada dali e aceita pela plataforma (*Correct Answer*):

![PassSec - Tela principal com as três missões concluídas e as flags](./images/Flag_The_Spare_Key.png)

```
01  The Break-In            CLEARED   18/20
02  The Stalker's Notebook  CLEARED   2/3
03  The Spare Key           CLEARED   Completed
PROGRESS: 3 / 3 — ALL CLEAR
```

> **Resposta:** `THM{MFA_St0ps_Br34ch3s}`
>
> *Observação de evidência:* não há prints do desenvolvimento desta missão. O nome da flag sugere que o tema é o uso de **MFA** para conter vazamentos de senha, mas isso é uma inferência. Se quiser detalhar o passo a passo, envie os prints da missão.

---

## 4. Cadeia de ataque (Kill Chain)

> A cadeia combina o incidente descrito na sala com a técnica treinada no jogo. A sala não informa como as senhas fracas foram descobertas no incidente real.

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. RECONHECIMENTO (T1593.001)                                              │
│    └─ Perfis públicos de redes sociais revelam nome, pet, ano de formatura,│
│       casamento e outras informações pessoais da vítima                    │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. ACESSO INICIAL — ADIVINHAÇÃO DE SENHAS (T1110.001 / T1078)              │
│    └─ Senhas fracas: snowflake123 (Frosty), santa (Jingle),                │
│       wareville1 (Tinsel)                                                  │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. IMPACTO — SISTEMA SLEIGHTRACK (T1565.001)                               │
│    └─ Contas de vários elfos acessadas e rotas de entrega de 3 regiões     │
│       adulteradas                                                          │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. CONTENÇÃO E APRENDIZADO                                                 │
│    └─ Incidente contido; foco em entender por que as senhas falharam       │
│       e o que torna uma senha forte                                        │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Flag de `The Break-In` | `THM{Ch3ckl1st_B34ts_H4ck3rs}` |
| 2 | Flag de `The Stalker's Notebook` | `THM{Y0ur_P0st5_4r3_Clu35}` |
| 3 | Flag de `The Spare Key` | `THM{MFA_St0ps_Br34ch3s}` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Sistema | SleighTrack (acesso não autorizado confirmado) |
| Conta | Elf Frosty — senha fraca `snowflake123` |
| Conta | Elf Jingle — senha fraca `santa` |
| Conta | Elf Tinsel — senha fraca `wareville1` |
| Impacto | Rotas de entrega de 3 regiões adulteradas |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Brute Force: Password Guessing | T1110.001 | Senhas como `santa` e `snowflake123` seriam adivinhadas facilmente |
| Valid Accounts | T1078 | Acesso ao SleighTrack usando contas legítimas de elfos |
| Search Open Websites/Domains: Social Media | T1593.001 | Perfis públicos usados para deduzir senhas em *The Stalker's Notebook* |
| Data Manipulation: Stored Data Manipulation | T1565.001 | Rotas de entrega de três regiões adulteradas |

---

## 8. Referências

- [TryHackMe — Key Under the Mat](https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12)
- [MITRE ATT&CK — T1110.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/)
- [MITRE ATT&CK — T1078 Valid Accounts](https://attack.mitre.org/techniques/T1078/)
- [MITRE ATT&CK — T1593.001 Social Media](https://attack.mitre.org/techniques/T1593/001/)
- [MITRE ATT&CK — T1565.001 Stored Data Manipulation](https://attack.mitre.org/techniques/T1565/001/)

---
