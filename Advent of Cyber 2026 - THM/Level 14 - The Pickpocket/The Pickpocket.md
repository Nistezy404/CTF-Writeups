# Writeup — The Pickpocket (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [The Pickpocket](https://tryhackme.com/room/malwareawareness-aoc2026-593d0b1e31) — Advent of Cyber 2026, Dia 14 |
| **Categoria** | Conscientização em Segurança / Malware e Info Stealer (sem código a analisar) |
| **Ferramenta principal** | Terminal Ubuntu (`peek-passwords.sh`, ferramenta simulada de info stealer) |
| **Host/Alvo** | Máquina Ubuntu da sala (`10.65.178.19`), navegador com senhas salvas |
| **Ameaça** | Info stealer (spyware) que lê as senhas salvas no navegador |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data** | 14/12/2026 |

---

## 1. Contexto do incidente

Em mais uma semana de "Blackout" em Wareville, McSkidy encontra em uma máquina recuperada um programa pequeno que estava rodando em segundo plano, sem mostrar nada. Ele não estava parado: extraía as senhas salvas nos navegadores das pessoas, uma máquina de cada vez. É por isso que os Bandits conseguiram entrar nos computadores da cidade como se fossem donos.

A sala é de conscientização. Não há código complexo para analisar. O objetivo é entender o que é malware, identificar os tipos principais, ver um info stealer em ação e conhecer os hábitos que o impedem.

![Contexto do Dia 14 - o programa que roubava senhas](./images/History.png)

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Terminal Ubuntu (`~/recovered-tool`) | Execução do `peek-passwords.sh`, simulação do info stealer |
| `./peek-passwords.sh` (sem argumentos) | Varredura do navegador em busca de logins salvos |
| `./peek-passwords.sh --target vault` | Tentativa de extrair dados do cofre do gerenciador de senhas |
| Tabela de tipos de malware (cartilha da sala) | Referência para classificar as ameaças |

---

## 3. Respostas das perguntas

### Pergunta 1 — Para que palavras "malware" é abreviação?

"Malware" é a união de **malicious software**, ou seja, software criado para trabalhar contra o usuário:

![Trecho que define malware e seus tipos](./images/Two_Words_for_Malware.png)

> **Resposta:** `Malicious Software`

---

### Pergunta 2 — Qual tipo de malware finge ser algo seguro para que você o abra?

O **Trojan** (cavalo de Troia) se apresenta como algo legítimo ou útil, como um presente, para convencer a pessoa a executá-lo:

![Tabela de tipos de malware - linha do Trojan](./images/Type_of_Malware.png)

> **Resposta:** `Trojan`

---

### Pergunta 3 — Qual tipo de malware observa e rouba seus dados discretamente? (uma palavra)

É o **Spyware**, a categoria que inclui os info stealers. Ele observa em silêncio e rouba os dados sem chamar atenção:

![Tabela de tipos de malware - linha do Spyware / info stealer](./images/Type_of_Malware_Steal_Your_Data.png)

> **Resposta:** `Spyware`

---

### Pergunta 4 — O que você deve usar no lugar do navegador para guardar suas senhas? (duas palavras)

Um **password manager** (gerenciador de senhas) é um aplicativo separado que guarda as senhas em um cofre protegido por uma senha mestra. Se o malware pegar o arquivo do cofre, recebe uma caixa trancada sem chave:

![Trecho sobre usar um gerenciador de senhas em vez do navegador](./images/Browser_Store_Credentials.png)

> **Resposta:** `Password Manager`

---

### Pergunta 5 — Qual é o nome do hábito de segurança, chamado de "verificação em duas etapas", que exige uma segunda coisa além da senha para entrar?

É a **Multi-Factor Authentication** (MFA), também chamada de autenticação multifator. Mesmo quem tem a senha precisa de um segundo fator, como um código de app, um toque no celular ou uma chave física:

![Trecho sobre ativar MFA como segundo passo de login](./images/MFA.png)

> **Resposta:** `Multi-Factor Authentication`

---

### Pergunta 6 — O info stealer consegue ler suas senhas criptografadas porque a chave que as destrava fica no mesmo `[ ? ]` das senhas. (uma palavra)

A chave fica no mesmo **computador** que as senhas. Por isso o info stealer consegue decifrá-las em segundos:

![Trecho explicando que a chave e as senhas ficam no mesmo lugar](./images/Info_Stealer_Read.png)

> **Resposta:** `Computer`

---

### Pergunta 7 — Uma cópia crackeada de um software caro é uma forma segura de economizar? (Yea/Nay)

Não. Software crackeado é a porta de entrada típica dos info stealers, então a resposta é **Nay**:

![Trecho sobre evitar versões crackeadas de software](./images/Cracked_Copy.png)

> **Resposta:** `Nay`

---

### Pergunta 8 — Qual flag está escondida entre os logins roubados?

Ao executar `./peek-passwords.sh` no navegador, a ferramenta encontra **4 logins salvos**: `mail.wareville.thm`, `bank.wareville.thm`, `shop.wareville.thm` e `forum.wareville.thm`. A flag aparece como a senha do login na loja, `b.baubles`:

![Saída do peek-passwords.sh com a flag entre os logins](./images/Flag.png)

> **Resposta:** `THM{y0ur_br0ws3r_sp1lls_secr3ts}`
>
> *Observação de evidência:* as senhas dos outros logins foram omitidas deste writeup, por serem dados da sala. A flag é a única senha relevante para a resposta.

---

### Pergunta 9 — Quando você apontou a ferramenta para o cofre do gerenciador de senhas, o que ela conseguiu roubar? (uma palavra)

A resposta é **Nothing**. O cofre está bloqueado por uma senha mestra que existe apenas na cabeça do usuário, não na máquina. Ao rodar `./peek-passwords.sh --target vault`, a ferramenta não encontra nada que valha a pena roubar:

![Tentativa no cofre do gerenciador de senhas, sem sucesso](./images/Password_Vault.png)

> **Resposta:** `Nothing`

---

### Pergunta 10 — "Eu entendo o que é um info stealer e conheço os hábitos que o param!"

Esta é uma confirmação de aprendizado, sem resposta a digitar. A sala solicita apenas que a pergunta seja marcada como concluída.

> **Resposta:** `No answer needed`

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. ISCA DE SOFTWARE GRATUITO OU PIRATEADO (T1204.002)                      │
│    └─ Programa "grátis" ou crackeado serve de porta de entrada             │
│       para o info stealer (vetor descrito na sala)                         │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. EXECUÇÃO SILENCIOSA DO INFO STEALER (Spyware)                           │
│    └─ O programa roda em segundo plano sem mostrar nada ao usuário         │
│       e observa os dados que passam pela máquina                           │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. LEITURA DAS SENHAS SALVAS NO NAVEGADOR (T1555.003)                      │
│    └─ As senhas estão criptografadas, mas a chave que as destrava          │
│       fica no mesmo computador, então o malware as decifra                 │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. COLETA DOS LOGINS (mail, bank, shop e forum .wareville.thm)             │
│    └─ Quatro logins salvos são extraídos, incluindo a flag                 │
│       escondida nas credenciais da loja                                    │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. TENTATIVA NO COFRE DO GERENCIADOR (T1555.005) SEM SUCESSO               │
│    └─ O cofre exige a senha mestra, que só existe na cabeça do             │
│       usuário. Nada é roubado: o hábito bloqueia o ataque                  │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | "Malware" é abreviação de quais palavras? | `Malicious Software` |
| 2 | Malware que finge ser seguro | `Trojan` |
| 3 | Malware que observa e rouba dados | `Spyware` |
| 4 | O que usar no lugar do navegador | `Password Manager` |
| 5 | Hábito de duas etapas | `Multi-Factor Authentication` |
| 6 | Onde fica a chave das senhas | `Computer` |
| 7 | Cópia crackeada é segura? | `Nay` |
| 8 | Flag entre os logins roubados | `THM{y0ur_br0ws3r_sp1lls_secr3ts}` |
| 9 | O que foi roubado do cofre | `Nothing` |
| 10 | Confirmação de aprendizado | `No answer needed` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Ferramenta simulada | `~/recovered-tool/peek-passwords.sh` (e `peek-passwords.py`) |
| Argumento de alvo | `--target vault` (tentativa no cofre do gerenciador) |
| Domínios com logins salvos | `mail.wareville.thm`, `bank.wareville.thm`, `shop.wareville.thm`, `forum.wareville.thm` |
| Logins encontrados | 4 (senhas omitidas neste writeup) |
| Flag | `THM{y0ur_br0ws3r_sp1lls_secr3ts}` |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Credentials from Web Browsers | T1555.003 | `peek-passwords.sh` lê os 4 logins salvos no navegador |
| Credentials from Password Stores: Password Managers | T1555.005 | Tentativa com `--target vault`, sem sucesso porque a senha mestra não está na máquina |
| User Execution: Malicious File | T1204.002 | Programa gratuito ou crackeado como vetor de entrada (descrito na sala, não demonstrado) |

> *Observação de evidência:* o vetor de entrada (software crackeado) é apresentado na sala como o caminho típico dos info stealers, e não aparece na captura. Por isso ele aparece como T1204.002 sem uma evidência direta na simulação.

---

## 8. Referências

- [TryHackMe — The Pickpocket](https://tryhackme.com/room/malwareawareness-aoc2026-593d0b1e31)
- [MITRE ATT&CK — T1555.003 Credentials from Web Browsers](https://attack.mitre.org/techniques/T1555/003/)
- [MITRE ATT&CK — T1555.005 Password Managers](https://attack.mitre.org/techniques/T1555/005/)
- [MITRE ATT&CK — T1204.002 Malicious File](https://attack.mitre.org/techniques/T1204/002/)

---
