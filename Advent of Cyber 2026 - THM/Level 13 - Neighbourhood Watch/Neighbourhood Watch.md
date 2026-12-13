# Writeup — Neighbourhood Watch (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Neighbourhood Watch](https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1) — Advent of Cyber 2026, Dia 13 |
| **Categoria** | Blue Team / Fundamentos de SOC e SIEM (Wareville Watch) |
| **Ferramenta principal** | Wareville Watch (console SIEM no navegador, com a visão da rede e a fila de alertas) |
| **Host/Alvo** | GRID-TRAIN-01 (controlador da rede de trens da Grid Training Centre) |
| **Ameaça** | Conexões repetidas a um destino não aprovado, seguidas de heartbeat parado (lead, não incidente confirmado) |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data** | 13/12/2026 |

---

## 1. Contexto do incidente

Wareville ficou às escuras. A SOC de McSkidy continua funcionando no gerador de reserva, e o painel mostra que hospital, banco e escola pararam de reportar. Apenas o Grid Training Centre mantém um alerta ativo. A tarefa é ler os registros coletados pelo SIEM, separar o que é rotina do que é suspeito e preparar um hand-off que diga o que foi observado e o que ainda precisa ser descoberto.

A sala é introdutória: não há máquina virtual, e tudo acontece no Wareville Watch.

![Contexto do incidente no Dia 13 - The town goes dark](./images/Historia_Contexto.png)

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Wareville Watch — visão da rede | Ver os dispositivos (hosts) enviando registros ao SIEM |
| Wareville Watch — registros de eventos | Ler origem, destino e ação de cada conexão |
| Wareville Watch — fila de alertas | Comparar o alerta do gerador com o contexto da agenda |
| Wareville Watch — hand-off | Montar a nota de escalonamento do caso W-1315 |

---

## 3. Respostas das perguntas

### Pergunta 1 — Qual dispositivo iniciou a conexão normal?

O primeiro registro da patrulha é de 08:02. A origem é o laptop da escola, e a ação foi `Allowed`:

![Registro normal das 08:02 mostrando SCHOOL-LAPTOP-03](./images/Dispositivo_Conexao_Normal.png)

> **Resposta:** `SCHOOL-LAPTOP-03`

---

### Pergunta 2 — Para onde a conexão estava indo?

O destino do mesmo registro é o site da escola:

![Destino da conexão normal: school.wareville.local](./images/Destino_Conexao.png)

> **Resposta:** `school.wareville.local`

---

### Pergunta 3 — Qual é a plataforma que coleta logs de toda a rede e aplica regras de detecção?

O SIEM reúne os registros dos dispositivos, os organiza em formato comum e aplica regras de detecção sobre eles:

![Trecho da cartilha mostrando o SIEM como plataforma de coleta](./images/Plataforma_Coleta_Logs.png)

> **Resposta:** `SIEM`

---

### Pergunta 4 — Logs gerados pelo próprio dispositivo, como um laptop ou servidor, são de que tipo?

São logs de **host**. Eles registram o que aconteceu dentro da máquina, como logins e acessos a arquivos, em contraste com os logs de rede:

![Trecho sobre fontes de log de host e de rede](./images/Logs_Nome_Host.png)

> **Resposta:** `host`

---

### Pergunta 5 — O que um SIEM aplica aos logs coletados para decidir o que precisa de atenção?

O SIEM aplica **regras de detecção** (detection rules), que descrevem atividades dignas de atenção. Quando uma regra bate, o SIEM gera um alerta:

![Trecho sobre correlação e regras de detecção no SIEM](./images/SIEM_Regras_Deteccao.png)

> **Resposta:** `detection rules`

---

### Pergunta 6 — Como chamamos um registro armazenado de um ou mais eventos?

Um **log** é um registro armazenado de um ou mais eventos. Um evento é uma ação única, e um alerta é um sinal que uma regra levanta para revisão:

![Trecho com o vocabulário: evento, log, alerta e incidente](./images/Tipo_Registro_Log.png)

> **Resposta:** `log`

---

### Pergunta 7 — Antes que qualquer regra de detecção bata nele, como chamamos o acesso único ao controlador do gerador às 08:05?

Antes de virar alerta, a ação é um **event** (evento). Quem transforma um evento em alerta é a regra de detecção:

![Evento de acesso ao gerador às 08:05 antes da regra de detecção](./images/Evento_Unico_Gerador.png)

> **Resposta:** `event`

---

### Pergunta 8 — Qual contexto mostrou que o alerta do gerador era esperado?

O horário, a origem e o destino do alerta batem com a checagem planejada do gerador. A agenda de manutenção diz "Daily generator status check: 08:05", então o alerta é esperado:

![Agenda de manutenção com a checagem diária do gerador às 08:05](./images/Generator_Log_Evento_08-05.png)

> **Resposta:** `maintenance schedule`

---

### Pergunta 9 — Um alerta, sozinho, confirma que um incidente aconteceu?

Não. Um alerta é um sinal para uma pessoa verificar, e um incidente é um problema de segurança já confirmado. Na patrulha, o alerta do gerador foi fechado como atividade esperada, sem confirmar nenhum incidente:

![Painel de decisão sobre o alerta do gerador](./images/Alerta_Isolado.png)

> **Resposta:** `No`

---

### Pergunta 10 — Qual destino não foi aprovado para `GRID-TRAIN-01`?

A lista de destinos aprovados do controlador é `updates.wareville.local` e `soc.wareville.local`. A conexão repetida foi para o IP `10.10.24.19`, que é um endereço bruto sem registro que o associe a um nome aprovado:

![Destino não aprovado 10.10.24.19 para GRID-TRAIN-01](./images/Destino_Nao_Aprovado.png)

> **Resposta:** `10.10.24.19`

---

### Pergunta 11 — O que aconteceu imediatamente depois das conexões repetidas?

Às 08:14, o controlador parou de enviar seu heartbeat para `soc.wareville.local`:

![Heartbeat parado logo após as conexões repetidas](./images/Heartbeat_Apos_Conexoes.png)

> **Resposta:** `The controller heartbeat stopped`

---

### Pergunta 12 — O que McSkidy deve fazer com o alerta?

A decisão medida é **Escalate for investigation**. Fechar o alerta descartaria um lead real, e declarar um ataque confirmado iria além do que os registros provam:

![Opções de decisão para o alerta do grid](./images/Acao_McSkidy_Alerta.png)

> **Resposta:** `Escalate for investigation`

---

### Pergunta 13 — Neste ponto, a atividade do grid é um incidente confirmado ou ainda um lead a investigar?

É um **lead**. Os registros mostram atividade incomum, mas ainda não respondem como a conexão foi feita, o que trafegou nela nem quem a originou:

![Estado atual do caso: lead ainda sem resposta completa](./images/Estado_Atual_Lead.png)

> **Resposta:** `lead`

---

### Pergunta 14 — O hand-off deve nomear quem causou a atividade?

Não. O hand-off registra o ativo afetado, a observação útil e a próxima ação. Quem causou a atividade ainda não foi estabelecido, então nomear alguém seria afirmar mais do que as evidências mostram:

![Nota de escalonamento com ativo, observação e próxima ação](./images/Nome_Causador_Handoff.png)

> **Resposta:** `No`

---

### Pergunta 15 — Qual flag aparece na tela de caso fechado do Wareville Watch?

Ao enviar o hand-off, o Wareville Watch fecha o caso e mostra a flag na tela de resumo:

![Tela de caso fechado com a flag](./images/Flag_Caso_Fechado.png)

> **Resposta:** `THM{EV1DENCE_B4_CL41MS}`

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. EVENTO NORMAL DE REFERÊNCIA (08:02)                                     │
│    └─ SCHOOL-LAPTOP-03 conecta a school.wareville.local, Allowed           │
│       Serve para entender como é uma conexão comum                         │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. ALERTA DO GERADOR COM CONTEXTO ESPERADO (08:05)                         │
│    └─ MCSKIDY-SOC acessa HOUSE-GENERATOR. A agenda prevê a checagem        │
│       diária às 08:05, então o alerta foi fechado como Expected activity   │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. CONEXÕES REPETIDAS A UM DESTINO NÃO APROVADO (08:13)                    │
│    └─ GRID-TRAIN-01 conecta três vezes a 10.10.24.19 (Allowed).            │
│       O destino não consta na lista aprovada (updates e soc.wareville)     │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. HEARTBEAT DO CONTROLADOR PARA (08:14)                                   │
│    └─ GRID-TRAIN-01 deixa de enviar heartbeat para soc.wareville.local.    │
│       Sequência que merece atenção, mas causa não estabelecida             │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. ESCALAÇÃO PARA INVESTIGAÇÃO (caso W-1315)                               │
│    └─ Alerta classificado como lead, não como incidente confirmado.        │
│       Flag final THM{EV1DENCE_B4_CL41MS} na tela de caso fechado           │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Dispositivo que iniciou a conexão normal | `SCHOOL-LAPTOP-03` |
| 2 | Destino da conexão normal | `school.wareville.local` |
| 3 | Plataforma que coleta logs e aplica regras | `SIEM` |
| 4 | Tipo de log gerado pelo próprio dispositivo | `host` |
| 5 | O que o SIEM aplica aos logs | `detection rules` |
| 6 | Nome do registro armazenado de eventos | `log` |
| 7 | Acesso único ao gerador antes da regra | `event` |
| 8 | Contexto que mostrou o alerta como esperado | `maintenance schedule` |
| 9 | Um alerta confirma um incidente? | `No` |
| 10 | Destino não aprovado para GRID-TRAIN-01 | `10.10.24.19` |
| 11 | O que aconteceu após as conexões repetidas | `The controller heartbeat stopped` |
| 12 | Ação de McSkidy com o alerta | `Escalate for investigation` |
| 13 | Atividade do grid: incidente ou lead? | `lead` |
| 14 | O hand-off nomeia quem causou a atividade? | `No` |
| 15 | Flag do caso fechado | `THM{EV1DENCE_B4_CL41MS}` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Ativo afetado | `GRID-TRAIN-01` (controlador da rede de trens) |
| Destino não aprovado | `10.10.24.19` (três conexões às 08:13, Allowed) |
| Destino de heartbeat | `soc.wareville.local` (heartbeat parado às 08:14) |
| Destino aprovado | `updates.wareville.local` (08:11, Allowed, rotina) |
| Sinal de contexto | `TBFC-LAPTOP-07` → `GRID-TRAIN-01`, "Test account sign-in", 08:12 |
| Gerador verificado | `MCSKIDY-SOC` → `HOUSE-GENERATOR`, 08:05 (esperado) |
| Caso | W-1315 |

---

## 7. Mapeamento MITRE ATT&CK

A sala é introdutória e não mapeia técnicas do MITRE ATT&CK. Os registros mostram atividade incomum, mas nenhuma técnica de ataque foi confirmada. Por isso, esta seção fica sem mapeamento.

> *Observação de evidência:* a conexão de teste em `TBFC-LAPTOP-07` às 08:12 é contexto, e não ação não autorizada. A sala trata a relação entre essa conta e o alerta como pista para investigação, não como prova.

---

## 8. Referências

- [TryHackMe — Neighbourhood Watch](https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1)
- [NIST SP 800-92 — Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final)

---
