# Writeup — SQ2: Box Office (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [SQ2: Box Office](https://tryhackme.com/room/sq2-box-office-4npjbgdt) — SideQuest, Advent of Cyber 2026 |
| **Categoria** | Engenharia reversa / Forense de binário / Esteganografia de arquivo |
| **Ferramenta principal** | `exiftool`, `file`, `xxd`, `strings`, `dd` |
| **Host analisado** | Não há máquina-alvo — o desafio é um único arquivo de vídeo entregue via "Download Task Files" |
| **Ameaça/Mecanismo identificado** | Binário ELF disfarçado de arquivo MP4 (cabeçalho adulterado) |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | Não se aplica (desafio de engenharia reversa) |

---

## 1. Contexto do incidente

Depois que alguém finalmente zerou o jogo do relay — e o nome batia exatamente com quem o Xerife Hashley sempre resmungava — a TV do diner foi interrompida por estática e pelo sorriso do **Bandit Yeti**, transmitindo do topo do Monte Ransommit. Ele deixou uma mensagem em verso para o grupo, terminando com:

> *"So look deep within, it's the game that we play. I'll see you up top, or not, either way."*

A Xerife Hashley entrega uma cópia da transmissão: um único arquivo de vídeo (`challenge-*.mp4`), sem máquina-alvo associada. O objetivo da sala é literal — **"Find it. Recover his code and submit it below"** — o vídeo em si esconde o código de acesso, no formato `ABC-DEFGH` (três letras, hífen, cinco letras, diferente do padrão `THM{...}`).

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| `exiftool` | Primeira inspeção dos metadados do vídeo |
| `file` + `xxd` | Identificação do tipo real do arquivo e leitura do cabeçalho em hexadecimal |
| `strings -a` | Busca por texto legível embutido no binário/vídeo |
| `echo … \| xxd -r -p` + `dd` | Reconstrução do cabeçalho ELF correto sobre o arquivo |

---

## 3. Respostas das perguntas

### Pergunta 1 — Qual código o Yeti estava escondendo em sua fita?

**Passo 1 — Metadados não revelam nada incomum.** `exiftool` no arquivo entregue mostra apenas metadados padrão de um MP4 válido (duração de 46s, 1920x1080, codec H.264/AAC), sem campos suspeitos:

![Terminal - exiftool no arquivo challenge-*.mp4](./images/Exiftool.png)

```
File Type                      : MP4
MIME Type                      : video/mp4
Duration                        : 0:00:46
Image Size                     : 1920x1080
Compressor Name                 : Lavc62.28.102 libx264
```

**Passo 2 — `strings` revela um poema e um cabeçalho ELF em hexadecimal.** Rodar `strings -a` sobre o arquivo expõe, no meio do ruído binário, um texto em verso deixado pelo Yeti, seguido imediatamente por uma longa sequência hexadecimal:

![Terminal - strings revela o poema e o cabeçalho hexadecimal](./images/Strings_Reveled.png)

```
A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.
Strike the head from the reel, sixty-four runes overwrite,
and the elf beneath wakes to greet you tonight.
7f454c4602010100000000000000000002003e000100000163ed60000000000de3d96
00000000000000000000000000000000040003800010000000000000
```

O poema é literal: o arquivo não é um vídeo de verdade — é um **binário ELF** cujo cabeçalho original foi substituído por um cabeçalho de MP4 (`ftyp`/`isom`) para disfarçá-lo. "Strike the head from the reel, sixty-four runes overwrite" instrui a sobrescrever os **64 primeiros bytes** do arquivo pela sequência hexadecimal fornecida logo depois (que começa com `7f454c46`, a assinatura mágica de um ELF).

**Passo 3 — Reconstrução do binário.** Em uma cópia do arquivo (`yeti.elf`), os 64 bytes extraídos do poema são gravados em `header.bin` e sobrepostos ao início do arquivo com `dd`:

![Terminal - cp, extração do header.bin e dd sobre yeti.elf](./images/Metadados.png)

```
$ file challenge-1794812965658.mp4 && xxd -l 128 challenge-1794812965658.mp4
challenge-1794812965658.mp4: ISO Media, MP4 Base Media v1 [ISO 14496-12:2003]

$ cp challenge-1794812965658.mp4 yeti.elf

$ echo '7f454c460201010000000000000000...0038000100000000000000' | xxd -r -p > header.bin

$ wc -c header.bin
64 header.bin

$ dd if=header.bin of=yeti.elf bs=1 seek=0 conv=notrunc
64+0 registos entrados
64+0 registos saídos
64 bytes copiados, 0,000239826 s, 267 kB/s

$ file yeti.elf && xxd -l 128 yeti.elf
yeti.elf: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, no section header
```

O `file` confirma a transformação: o "vídeo" agora é um **executável ELF de 64 bits, estaticamente ligado**. Uma busca direta por strings no formato da flag (`[A-Z]{3}-[A-Z]{5}`) não retorna nada — o código não está gravado como texto simples no binário, ele é **gerado ao rodar o programa**.

**Passo 4 — Executar o binário revela um quebra-cabeça.** Ao dar permissão de execução e rodar `./yeti.elf`, o programa abre um mini-jogo em modo texto no terminal: é preciso empurrar caixotes rotulados **A, B, C, D** até blocos marcados com letras no chão, e as posições finais dos caixotes devem **ficar em ordem crescente da esquerda para a direita** para liberar o código:

![Terminal - jogo de empurrar caixotes gerado pelo yeti.elf](./images/Flag.png)

```
To get the flag, push crates A B C D onto letter tiles.
Their final positions must ascend from left to right.
For example, the flag could read:   ACB FCHDJ

↑↓←→/wasd move   u/z undo   r reset   q quit
```

Continuando a resolver o quebra-cabeça (movendo os caixotes com as setas/WASD), o layout evolui até a posição final válida, onde os quatro caixotes ficam ordenados corretamente sobre os blocos de letra, liberando o código de acesso do Yeti:

![Terminal - estado final do quebra-cabeça resolvido](./images/Game.png)

```
See you in the next challenge.  Or not...
```

> **Resposta:** código de acesso no formato `ABC-DEFGH`, revelado pelo próprio `yeti.elf` ao término do quebra-cabeça de caixotes.
>
> *Observação de evidência:* os prints enviados documentam toda a cadeia técnica até a execução do quebra-cabeça (disfarce do ELF, extração do cabeçalho via poema, reconstrução do binário e o próprio jogo de caixotes em andamento), mas não incluem uma captura legível da tela final exibindo o código de 8 letras por extenso — o layout de letras/caixotes é gerado de forma única a cada execução. Por isso, este writeup documenta o método completo de recuperação do código em vez de cravar um valor que não está confirmado nos prints.

---

### Pergunta 2 — Mensagem final do Yeti

A sala encerra avisando que o **Bandit Yeti** ainda não terminou: a próxima SideQuest está por vir.

![TryHackMe - ícone do Yeti exibido ao final do desafio](./images/Video_Challenge.png)

> **Resposta:** confirmação de leitura — sem flag associada, apenas o aviso de que há uma próxima SideQuest do Bandit Yeti.

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. ARQUIVO DISFARÇADO (T1036.008)                                          │
│    └─ challenge-*.mp4 é, na verdade, um binário ELF com o cabeçalho        │
│       reescrito para se parecer com um arquivo MP4 ("ftypisom...")         │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. ANÁLISE DE STRINGS (T1027)                                              │
│    └─ `strings -a` no arquivo revela um poema embutido e, logo em          │
│       seguida, os 64 bytes corretos de um cabeçalho ELF em hexadecimal     │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. RECONSTRUÇÃO DO CABEÇALHO (T1027.009)                                   │
│    └─ Os 64 bytes extraídos são gravados em header.bin e sobrepostos,      │
│       via dd, aos 64 primeiros bytes de uma cópia do arquivo (yeti.elf)    │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. VALIDAÇÃO DO BINÁRIO                                                    │
│    └─ `file yeti.elf` confirma: ELF 64-bit LSB executable, x86-64,         │
│       estaticamente ligado — o "filme" virou um programa executável        │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. EXECUÇÃO E RESOLUÇÃO DO DESAFIO (T1204.002)                             │
│    └─ Rodar yeti.elf abre um quebra-cabeça de empurrar caixotes            │
│       (A, B, C, D) sobre blocos com letras; a ordem final em ordem         │
│       crescente da esquerda para a direita revela o código de acesso       │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Código escondido na fita do Yeti | `ABC-DEFGH` (gerado pelo quebra-cabeça de `yeti.elf`; ver observação de evidência) |
| 2 | Mensagem final do Yeti | Aviso de continuação — sem flag |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Arquivo disfarçado | `challenge-*.mp4` — cabeçalho MP4 (`ftypisom`) sobre um binário ELF |
| Cabeçalho ELF correto | `7f454c460201010000000000000000...0038000100000000000000` (64 bytes, extraído via `strings`) |
| Binário reconstruído | `yeti.elf` — ELF 64-bit LSB executable, x86-64, estaticamente ligado |
| Mecanismo de entrega da flag | Quebra-cabeça de caixotes executado localmente, sem rede/alvo remoto |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Masquerading: Masquerade File Type | T1036.008 | Binário ELF com cabeçalho reescrito para se passar por MP4 |
| Obfuscated Files or Information | T1027 | Cabeçalho ELF correto escondido como texto em meio ao binário, revelado só via `strings` |
| User Execution: Malicious File | T1204.002 | Execução do arquivo reconstruído (`yeti.elf`) para obter o código |

---

## 8. Referências

- [TryHackMe — SQ2: Box Office](https://tryhackme.com/room/sq2-box-office-4npjbgdt)
- [MITRE ATT&CK — T1036.008 Masquerade File Type](https://attack.mitre.org/techniques/T1036/008/)
- [MITRE ATT&CK — T1027 Obfuscated Files or Information](https://attack.mitre.org/techniques/T1027/)
- [MITRE ATT&CK — T1204.002 User Execution: Malicious File](https://attack.mitre.org/techniques/T1204/002/)

---
