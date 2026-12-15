# Writeup — Who Turned Out the Lights? (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Who Turned Out the Lights?](https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg) — Advent of Cyber 2026, Dia 15 |
| **Categoria** | DFIR / Análise de Tráfego de Rede (PCAP) |
| **Ferramenta principal** | Wireshark (display filters, painel de lista de pacotes e Follow HTTP Stream) |
| **Host/Alvo** | Painel administrativo da rede elétrica de Wareville (`10.80.74.54`) |
| **Ameaça** | Requisições HTTP dos GET Bandits para desligar a energia da cidade e enviar comandos a um servidor externo |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data** | 15/12/2026 |

---

## 1. Contexto do incidente

Antes de o gerador assumir, o SOC de McSkidy salvou uma captura de pacotes da rede de Wareville. Ela está em `artefacts/blackout.pcapng`, e a tarefa é reconstruir como os GET Bandits desligaram a energia e para onde estavam enviando as instruções. O método é o mesmo do arquivo de treino, `training.pcapng`, que serve como referência para o formato das requisições e a leitura das credenciais.

![Contexto do Dia 15 - o SOC salvou o tráfego antes do blackout](./images/History.png)

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Wireshark — barra de filtro | Isolar apenas o tráfego HTTP (`http`) e seguir um fluxo específico (`tcp.stream eq N`) |
| Wireshark — lista de pacotes | Ler origem, destino, protocolo e informações de cada pacote |
| Wireshark — detalhes do pacote | Expandir o cabeçalho Authorization e ver as credenciais decodificadas |
| Follow HTTP Stream | Ler a conversa completa de uma requisição e sua resposta |

---

## 3. Respostas das perguntas

### Pergunta 1 — Qual é o nome de um único "envelope" de dados enviado pela rede?

Um envelope de dados enviado pela rede é um **packet** (pacote). Cada pacote carrega um cabeçalho com origem e destino, além do conteúdo:

![Trecho que define pacote como envelope de dados](./images/Envelope_in_Data.png)

> **Resposta:** `packet`

---

### Pergunta 2 — Qual informação atua como o endereço "de" e "para" nesse envelope?

O **IP address** (endereço IP) de origem e de destino funciona como o remetente e o destinatário do pacote:

![Trecho sobre o endereço de origem e destino no pacote](./images/Piece_of_Destination.png)

> **Resposta:** `IP address`

---

### Pergunta 3 — Qual é o nome para uma gravação salva de tráfego de rede? (quatro letras)

A gravação salva é uma **PCAP** (packet capture), um arquivo que guarda todos os pacotes que cruzaram a rede em um intervalo de tempo, na ordem em que chegaram:

![Trecho que define PCAP como gravação de tráfego](./images/Name_of_Save_Record.png)

> **Resposta:** `PCAP`

---

### Pergunta 4 — Qual display filter mostra apenas o tráfego web (de sites)?

Digitando `http` na barra de filtro do Wireshark, a lista fica restrita aos pacotes HTTP:

![Filtro http aplicado no Wireshark](./images/Filter_Web.png)

> **Resposta:** `http`

---

### Pergunta 5 — Na lista de pacotes, qual coluna mostra para qual computador o pacote foi enviado?

A coluna **Destination** indica o destino de cada pacote, e a coluna **Source** indica a origem:

![Colunas Source e Destination na lista de pacotes](./images/Column_of_Destination.png)

> **Resposta:** `Destination`

---

### Pergunta 6 — Usando Follow HTTP Stream no arquivo de treino, qual palavra única aparece no título da página?

Seguindo o stream HTTP da resposta 200 do arquivo `training.pcapng`, a tag `<title>` contém a palavra **welcome**:

![Follow HTTP Stream mostrando a tag title com welcome](./images/Single_Word_in_HTTP.png)

> **Resposta:** `welcome`

---

### Pergunta 7 — A página de login da equipe rejeita uma requisição e aceita a seguinte. Quais credenciais a requisição aceita usa para entrar?

No cabeçalho `Authorization: Basic`, a credencial aparece codificada em Base64 (`dG93bmhhbGw6Z2luZ2VyYnJlYWQ=`). O Wireshark a decodifica em `townhall:gingerbread`. Base64 não é criptografia: é apenas outra forma de escrever o texto:

![Credencial decodificada no cabeçalho Authorization do arquivo de treino](./images/Credentials_Training.png)

> **Resposta:** `townhall:gingerbread`

---

### Pergunta 8 — Qual User-Agent o atacante usa em suas requisições?

O cabeçalho `User-Agent` das requisições do atacante é **GET-Bandits/1.0**. Ele aparece tanto no `GET /admin` quanto no `POST /admin/blackout`:

![Cabeçalho User-Agent GET-Bandits/1.0 no blackout.pcapng](./images/User_Agent_Blackout.png)

> **Resposta:** `GET-Bandits/1.0`

---

### Pergunta 9 — Qual página o atacante pediu para cortar a energia?

A requisição `POST /admin/blackout` (quadro 79, de `10.80.106.200` para `10.80.74.54`) é a que desliga a energia. A resposta do servidor é `200 OK`:

![POST /admin/blackout com a requisição que corta a energia](./images/Page_of_Cute_Power.png)

> **Resposta:** `/admin/blackout`

---

### Pergunta 10 — Quais credenciais o atacante usou para entrar no painel administrativo da rede elétrica de Wareville?

A requisição `GET /admin` sem credencial retorna `401 UNAUTHORIZED`. A requisição seguinte, com o cabeçalho `Authorization: Basic`, recebe `200 OK`. Decodificando o Base64 (`Z3JpZG9wczpibGFjazB1dA==`), chega-se a `gridops:black0ut`:

![Credenciais gridops:black0ut no cabeçalho Authorization](./images/Credentials_Blackout.png)

> **Resposta:** `gridops:black0ut`

---

### Pergunta 11 — Seguindo os streams, qual flag você encontrou?

Seguindo o stream TCP 12, a comunicação `GET /checkin?id=6` vai de `10.10.44.77` para `203.0.113.66:8080`, e a resposta JSON contém a flag no campo `flag`:

![Follow HTTP Stream do checkin com a flag no JSON](./images/Flag.png)

```
{"flag":"THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}","status":"ack"}
```

> **Resposta:** `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}`

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. CAPTURA DO TRÁFEGO DA REDE ANTES DO BLACKOUT (PCAP)                     │
│    └─ O SOC salvou blackout.pcapng com os pacotes da rede de Wareville     │
│       nos minutos finais, antes de o gerador assumir                       │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. ACESSO A LOGIN DE EQUIPE (training.pcapng, Basic Auth)                  │
│    └─ Credencial townhall:gingerbread enviada em Base64 no cabeçalho       │
│       Authorization. A segunda requisição é aceita após a primeira falhar  │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. ACESSO AO PAINEL ADMIN DA REDE ELÉTRICA (T1078)                         │
│    └─ GET /admin retorna 401 sem credencial e 200 com gridops:black0ut,    │
│       usando o User-Agent GET-Bandits/1.0 (10.80.106.200 -> 10.80.74.54)   │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. DESLIGAMENTO DA ENERGIA (POST /admin/blackout)                          │
│    └─ Requisição POST enviada ao painel retorna 200 OK. A página           │
│       solicitada é /admin/blackout                                         │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. COMUNICAÇÃO COM SERVIDOR DE COMANDO (T1071.001)                         │
│    └─ 10.10.44.77 envia GET /checkin?id=N para 203.0.113.66:8080           │
│       e recebe JSON. A resposta do id=6 contém a flag THM{...}             │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Envelope de dados na rede | `packet` |
| 2 | Informação de origem e destino | `IP address` |
| 3 | Gravação salva de tráfego (4 letras) | `PCAP` |
| 4 | Display filter do tráfego web | `http` |
| 5 | Coluna do computador de destino | `Destination` |
| 6 | Palavra no título da página (treino) | `welcome` |
| 7 | Credenciais aceitas na página de login (treino) | `townhall:gingerbread` |
| 8 | User-Agent do atacante | `GET-Bandits/1.0` |
| 9 | Página para cortar a energia | `/admin/blackout` |
| 10 | Credenciais no painel da rede elétrica | `gridops:black0ut` |
| 11 | Flag encontrada nos streams | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| IP do atacante | `10.80.106.200` |
| Painel alvo (rede elétrica) | `10.80.74.54` (`/admin`, `/admin/blackout`) |
| User-Agent | `GET-Bandits/1.0` |
| Credenciais usadas | `gridops:black0ut` (Basic Auth, em Base64) |
| Host que faz check-in | `10.10.44.77` |
| Servidor de comando | `203.0.113.66:8080` (`/checkin?id=N`, respostas JSON) |
| Flag | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Valid Accounts | T1078 | Login no `/admin` com `gridops:black0ut` após o 401 inicial |
| Application Layer Protocol: Web Protocols | T1071.001 | Check-ins em `/checkin?id=N` com respostas JSON para `203.0.113.66:8080` |
| Impact (desligamento da energia) | — | `POST /admin/blackout` seguido de `200 OK`. Não há ID do ATT&CK para ICS nesta classificação |

> *Observação de evidência:* a sala não cita técnicas do MITRE. A relação entre o POST em `/admin/blackout` e o corte real da energia é inferida pela página e pelo nome do caminho, e não por um log do sistema elétrico. A requisição de treino em `training.pcapng` mostra o mesmo padrão de Basic Auth, mas em outra máquina.

---

## 8. Referências

- [TryHackMe — Who Turned Out the Lights?](https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg)
- [MITRE ATT&CK — T1078 Valid Accounts](https://attack.mitre.org/techniques/T1078/)
- [MITRE ATT&CK — T1071.001 Application Layer Protocol: Web Protocols](https://attack.mitre.org/techniques/T1071/001/)
- [Wireshark — Display Filter Reference](https://www.wireshark.org/docs/dfref/)

---
