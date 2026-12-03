# Writeup — Who's Home? (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Who's Home?](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91) — Advent of Cyber 2026, Dia 1 |
| **Categoria** | DFIR / Windows User Accounts / Log Analysis |
| **Ferramenta principal** | **Local Users and Groups** + **Event Viewer** (ElfOS) |
| **Host comprometido** | Wareville Workstation (ElfOS) |
| **Ameaça identificada** | Conta local não autorizada `betti_user` |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | 29/11/2026 23:47:36 (criação da conta, no horário do host) |

---

## 1. Contexto do incidente

McSkidy recupera o acesso ao seu **SOC** (*Security Operations Centre*) e percebe que, apesar de estar sozinha em Wareville, há sinais de outra pessoa ativa: pode ser um morador que também não caiu na suspeita oferta de fim de ano, ou um visitante indesejado. A missão é descobrir quem está ativo analisando as **contas de usuário** da *Wareville Workstation*, encontrar a conta que não deveria existir e desabilitá-la. A estação roda o **ElfOS**, um sistema fictício que funciona como o Windows e usa os mesmos Event IDs.

![TryHackMe - Cenário da sala e objetivos de aprendizagem](./images/Story_Scene.png)

Os objetivos da sala são entender o papel do sistema operacional nas contas de usuário, diferenciar contas padrão e administradoras, usar o *Local Users and Groups* e o *Event Viewer* e identificar e desabilitar uma conta suspeita. Na tarefa introdutória, à pergunta *What tells hardware what to do?* a resposta é `operating system`.

A área de trabalho do ElfOS reúne *Local Users and Groups*, *Event Viewer*, *Mail*, *Notice Board*, *Recycle Bin* e até um jogo *Snake* (sem relação com as respostas):

![ElfOS - Área de trabalho da Wareville Workstation com o jogo Snake](./images/Snake_Game.png)

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Mail | Leitura dos e-mails de McSkidy para identificar o funcionário do mês |
| Recycle Bin + Notepad | Recuperação de arquivos apagados para identificar o novo estagiário |
| Event Viewer | Análise do log **Security** (criação de contas, logons e alterações) |
| Local Users and Groups | Revisão das contas locais e desativação da conta suspeita |

---

## 3. Respostas das perguntas

### Pergunta 1 — Quem é o funcionário do mês?

No aplicativo **Mail** (`mcskidy@tbfc.example`), a mensagem mais recente da caixa de entrada é um comunicado do RH anunciando o funcionário do mês:

![Mail - E-mail do RH anunciando Vihari como funcionária do mês](./images/Employee_of_Mounth.png)

```
From:    TBFC HR <hr@tbfc.example>
To:      All Staff <staff@tbfc.example>
Date:    30 Nov, 15:42
Subject: Employee of the Month: Vihari!
```

O e-mail informa que Vihari é a **IT Lead** e que fará acessos **remotos** durante o feriado para monitorar os sistemas. Esse contexto importa na análise dos logs: atividade remota dela é esperada e não deve ser tratada como intrusão sem outras evidências.

> **Resposta:** `Vihari`

---

### Pergunta 2 — Quem é o novo estagiário?

Na **Recycle Bin** há três itens apagados. O arquivo `secret_santa_ideas.txt` traz ideias de presente para uma pessoa e cita uma caneca com os dizeres *WORLD'S OKAYEST INTERN*:

![Recycle Bin - Arquivo secret_santa_ideas.txt citando Buzz](./images/New_Intern.png)

```
Secret Santa for Buzz (£10!!)

- mug that says WORLD'S OKAYEST INTERN
- cable ties (he'll need them)
- NOT a singing fish
```

> **Resposta:** `Buzz`

---

### Pergunta 3 — Flag recebida após desabilitar a conta do impostor

**Passo 1 — Identificar a conta suspeita.** No **Event Viewer**, em *Windows Logs > Security* (16 eventos), o evento **4720** (*A user account was created*) mostra que a conta `betti_user` foi criada pela conta `Administrator` às 23:47 do dia 29/11, perto da meia-noite:

![Event Viewer - Evento 4720 com a criação da conta betti_user](./images/Event_Created_New_User.png)

```
Event ID:       4720 — User Account Management
Source:         ElfOS-Security-Auditing
Date and Time:  29/11/2026 23:47:36
Subject:        Administrator
New Account:    betti_user
```

**Passo 2 — Desabilitar a conta.** Em **Local Users and Groups**, abrir as propriedades de `betti_user`, marcar **Account is disabled** na aba *General* e clicar em **Apply**. A estação confirma o bloqueio e exibe a flag:

![Local Users and Groups - Conta betti_user desabilitada e flag](./images/Flag.png)

```
Account disabled. Whoever was hiding in this machine is locked out... for now.
FLAG  THM{b3tt1_d4ngs_l0ck3d_0ut}

Event ID 4725 — User Account Management — 01/12/2026 08:07:30
```

> **Resposta:** `THM{b3tt1_d4ngs_l0ck3d_0ut}`
>
> *Observação de evidência:* o log Security também registra outro evento **4720** em `30/11/2026 10:05:22` e vários logons **4624**, cujos detalhes não aparecem nos prints. Por isso, este writeup não atribui esses eventos a nenhuma conta. Recomenda-se abri-los para confirmar quais logons pertencem a `betti_user`.

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. ACESSO ADMINISTRATIVO (T1078.003)                                       │
│    └─ A conta "Administrator" é a autora da criação da nova conta.         │
│       A sala aponta senhas como causa raiz; o método não foi investigado   │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. PERSISTÊNCIA — CRIAÇÃO DE CONTA LOCAL (T1136.001)                       │
│    └─ 29/11/2026 23:47:36 — Evento 4720: criação de "betti_user"           │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. DETECÇÃO                                                                │
│    └─ Análise do log Security no Event Viewer (IDs 4720 e 4624)            │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. CONTENÇÃO                                                               │
│    └─ 01/12/2026 08:07:30 — "betti_user" desabilitada (Evento 4725)        │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Funcionário do mês | `Vihari` |
| 2 | Novo estagiário | `Buzz` |
| 3 | Flag após desabilitar a conta do impostor | `THM{b3tt1_d4ngs_l0ck3d_0ut}` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Conta local | `betti_user` (conta não autorizada) |
| Evento | `4720` em 29/11/2026 23:47:36 (criação de `betti_user` por `Administrator`) |
| Conta utilizada | `Administrator` (autora da criação; uso indevido inferido do cenário) |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Valid Accounts: Local Accounts | T1078.003 | Conta `Administrator` usada para criar `betti_user` |
| Create Account: Local Account | T1136.001 | Evento 4720 registrando a criação de `betti_user` |

---

## 8. Referências

- [TryHackMe — Who's Home?](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91)
- [Microsoft Learn — Event 4720: A user account was created](https://learn.microsoft.com/fi-fi/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4720)
- [Microsoft Learn — Event 4725: A user account was disabled](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4725)
- [MITRE ATT&CK — T1078.003 Valid Accounts: Local Accounts](https://attack.mitre.org/techniques/T1078/003/)
- [MITRE ATT&CK — T1136.001 Create Account: Local Account](https://attack.mitre.org/techniques/T1136/001/)

---
