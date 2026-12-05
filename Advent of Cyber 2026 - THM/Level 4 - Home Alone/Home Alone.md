# Writeup — /home Alone (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [/home Alone](https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg) — Advent of Cyber 2026, Dia 4 |
| **Categoria** | Linux Fundamentals / Enumeração local |
| **Ferramenta principal** | Terminal Linux (`pwd`, `ls`, `cat`, `cd`, `less`, `grep`) |
| **Host analisado** | `ECTO1-WEB` (máquina de teste esquecida na Wareville Data Centre) |
| **Ameaça identificada** | Segredo (`THM{...}`) embutido em texto simples dentro de um script `.sh` publicamente acessível |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | Não se aplica (inventário/laboratório) |

---

## 1. Contexto do incidente

Com Wareville deserta, McSkidy passa as últimas horas fazendo o trabalho menos glamouroso da segurança: um **inventário**. Para defender a cidade sozinha, ela precisa saber exatamente o que está ligado, o que está rodando e o que pode ser usado como arma. Andando pela **Wareville Data Centre**, catalogando tudo no seu inventário do SOC, ela encontra no canto uma **máquina de teste antiga**, empoeirada, quieta, claramente sem uso há muito tempo — mas ainda com o login de uma época que ela nem lembra bem qual foi.

![TryHackMe - Conexão e objetivos de aprendizagem](./images/History.png)

O objetivo da sala é básico de linha de comando Linux: navegar pelo sistema de arquivos, ler o conteúdo de um arquivo, checar informações do sistema e investigar um serviço em execução.

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| `pwd`, `ls`, `ls -l`, `ls -a` | Localizar e listar o diretório do usuário e do serviço web |
| `cat` | Ler o conteúdo de `notes.txt` e inspecionar o script `call-ecto1.sh` |
| `cd` | Navegar até `/var/www/ecto1` |
| `cat ... \| less` | Ler o script completo com rolagem |
| `cat ... \| grep thm` / `grep THM` | Localizar a linha que expõe a flag no script |

---

## 3. Resposta da pergunta

### Pergunta 1 — Qual é o segredo revelado no arquivo de script?

**Passo 1 — Orientação inicial.** Logada como `mcskidy` em `ECTO1-WEB`, a primeira checagem é o diretório atual e seu conteúdo:

![Terminal - pwd, ls e cat notes.txt em /home/mcskidy](./images/Notes.png)

```
mcskidy@ECTO1-WEB:~$ pwd
/home/mcskidy
mcskidy@ECTO1-WEB:~$ ls
notes.txt
mcskidy@ECTO1-WEB:~$ cat notes.txt
2025-11-02 23:07
starting development
TODO: think of a name

2025-11-09 21:47
things are not great, branching is horrible
might need to use regex
thought of calling it ELIZA but could be misleading
TECHNO does not sound right either
TODO: find a proper name

2025-11-15 01:17
it does something, not sure what
answers are all over the place
named it ECTO1 in the end, it sounds nice
TODO: polish the interface

2025-11-16 16:40
milk
potatoes
eggs
candy
TODO: use a real grocery list app

2025-11-30 11:56
leaving everything running before the holidays
hope nothing breaks
TODO: add guardrails
```

O `notes.txt` é um diário de desenvolvimento: McSkidy (no passado) estava criando um projeto batizado de **ECTO1**, inspirado em um chatbot estilo ELIZA, e deixou tudo rodando antes do recesso — exatamente a máquina esquecida que ela encontrou agora.

**Passo 2 — Localizar o serviço web.** O Apache guarda o conteúdo padrão em `/var/www/`, então essa é a próxima parada:

![Terminal - cd /var/www/ecto1 e listagem dos arquivos](./images/Call-Ecto_Script.png)

```
mcskidy@ECTO1-WEB:~$ cd /var/www/
mcskidy@ECTO1-WEB:/var/www$ ls
ecto1  html
mcskidy@ECTO1-WEB:/var/www$ cd ecto1/
mcskidy@ECTO1-WEB:/var/www/ecto1$ ls
call-ecto1.sh  index.html  quotes.txt
mcskidy@ECTO1-WEB:/var/www/ecto1$ cat call-ecto1.sh
#!/bin/bash
# call-ecto1.sh - dual CLI/CGI script.
...
```

O nome `call-ecto1.sh`, com extensão `.sh`, entrega que não é uma página comum, e sim um **script Bash** — o verdadeiro motor por trás do "ECTO1".

**Passo 3 — Ler o script inteiro.** Com `cat ... | less`, é possível rolar por todo o conteúdo do script:

![Terminal - script completo lido com less](./images/FInal.png)

O script é um chatbot estilo ELIZA (`urldecode`, `random_quote`, `reply`), com uma lista de prioridades que casam a mensagem recebida com padrões de texto (regex) antes de responder. A primeira prioridade da função `reply()` já chama atenção:

```bash
reply() {
    local input="$1"
    local input_lc="${input,,}"

    # Prio 1. Flag trigger
    if [[ "$input_lc" =~ (secret|code|password|christmas|xmas|santa|holiday|winter) ]]; then
        echo "Glad you asked, I have something for you: THM{m3rry_chr1stm4s_mcsk1dy}"
        return
    fi

    # Prio 2. SW quotes
    if [[ "$input_lc" =~ (general|kenobi|star wars) ]]; then
        random_quote
        return
    fi
    ...
```

As demais prioridades tratam saudações, perguntas sobre a identidade do bot, despedidas e, por fim, um conjunto de respostas genéricas estilo ELIZA como repescagem. No fim do arquivo, o script decide se roda como CGI (via `$GATEWAY_INTERFACE`) ou diretamente pela linha de comando.

**Passo 4 — Confirmar a flag diretamente, sem precisar interagir com o bot.** Em vez de conversar com o script para acionar a *Prio 1*, basta filtrar o próprio arquivo:

![Terminal - grep no script revelando a flag](./images/Flag_in_Script.png)

```
mcskidy@ECTO1-WEB:/var/www/ecto1$ cat call-ecto1.sh | grep thm
mcskidy@ECTO1-WEB:/var/www/ecto1$ cat call-ecto1.sh | grep THM
        echo "Glad you asked, I have something for you: THM{m3rry_chr1stm4s_mcsk1dy}"
```

A linha confirma que o segredo está **em texto simples, embutido diretamente no código-fonte** do script, acessível a qualquer pessoa com leitura no arquivo — sem precisar nem executar o chatbot.

> **Resposta:** `THM{m3rry_chr1stm4s_mcsk1dy}`

Ao final, McSkidy reconhece o próprio código: "Nenhuma IA de verdade aqui, só casamento de padrões em palavras-chave. Clássico eu-do-passado, até colocando segredos em scripts."

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. INVENTÁRIO (contexto da sala)                                           │
│    └─ McSkidy encontra na Wareville Data Centre uma máquina de teste       │
│       antiga, esquecida, ainda com um web server ativo                     │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. ENUMERAÇÃO LOCAL (T1083 / T1005)                                        │
│    └─ pwd, ls, cat notes.txt em /home/mcskidy revelam o histórico de       │
│       desenvolvimento de um projeto chamado ECTO1                          │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. DESCOBERTA DO SERVIÇO WEB (T1083)                                       │
│    └─ cd /var/www/ecto1 lista call-ecto1.sh, index.html e quotes.txt       │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. ANÁLISE DO SCRIPT CGI (T1552.001)                                       │
│    └─ cat call-ecto1.sh | less mostra o script completo: um chatbot        │
│       estilo ELIZA, rodando como CGI ou via linha de comando               │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. EXPOSIÇÃO DO SEGREDO                                                    │
│    └─ grep -i thm call-ecto1.sh encontra a frase de gatilho que            │
│       devolve a flag embutida no próprio código                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Segredo revelado no arquivo de script | `THM{m3rry_chr1stm4s_mcsk1dy}` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Host | `ECTO1-WEB` — máquina de teste esquecida, com serviço web ativo |
| Arquivo | `/var/www/ecto1/call-ecto1.sh` — script CGI/CLI com segredo em texto simples |
| Projeto | ECTO1 — chatbot estilo ELIZA, criado por McSkidy (desenvolvimento documentado em `/home/mcskidy/notes.txt`) |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| File and Directory Discovery | T1083 | Navegação por `/home/mcskidy` e `/var/www/ecto1` com `pwd`, `ls` e `cd` |
| Data from Local System | T1005 | Leitura de `notes.txt` e `call-ecto1.sh` com `cat` |
| Unsecured Credentials: Credentials in Files | T1552.001 | Flag/segredo gravado em texto simples dentro do código do script |

---

## 8. Referências

- [TryHackMe — /home Alone](https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg)
- [MITRE ATT&CK — T1083 File and Directory Discovery](https://attack.mitre.org/techniques/T1083/)
- [MITRE ATT&CK — T1552.001 Credentials in Files](https://attack.mitre.org/techniques/T1552/001/)

---
