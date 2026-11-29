# Writeup — Snow Trail (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Snow Trail](https://tryhackme.com/room/snowtrail) |
| **Categoria** | DFIR / Interactive 3D Investigation Lab |
| **Empresa fictícia** | TBFC (The... Big... Finance Company) |
| **Cidade do incidente** | Wareville |
| **Autor** | Mauricio Robert — Faculdade Impacta |
| **Data do laboratório** | 01/12/2026 (evento), investigação em 19/11/2026 |

---

## 1. Contexto do incidente

*"Wareville's gone quiet, too quiet. The streets are empty, the shops are deserted, and there isn't a single soul in sight. Something drew everyone away while they slept, and by the time the sun came up, a breach had hit the TBFC offices."*

**Snow Trail** é um laboratório interativo em 3D (escape-room de DFIR) no qual o jogador assume o papel do único investigador disponível após uma invasão ao escritório da TBFC. Um **Assistente Digital** (via smartphone) guia a investigação, enviando tarefas uma a uma e alertando que o invasor tomou controle de vários dispositivos da rede local, incluindo aparelhos **IoT (Internet of Things)**.

O objetivo da investigação se divide em duas frentes:

1. **Reunir 5 pistas (clues)** espalhadas pelo escritório, cada uma reconstruída a partir de evidências digitais corrompidas ou escondidas (vídeo de CCTV, logs de rede, perfil de navegador, imagem corrompida).
2. **Identificar e desconectar os 3 dispositivos IoT** comprometidos pelo invasor antes que ele continue usando-os para manter acesso à rede do escritório.

---

## 2. Ferramentas e mecânicas do laboratório

| Ferramenta (in-game) | Finalidade |
|---|---|
| **Case File** | Painel que acumula todas as evidências/pistas coletadas |
| **Digital Assistant** (smartphone) | Envia as tarefas (Task 1 a Task 5) e dicas sobre os dispositivos IoT |
| **Video Processor** | Restaura footage de CCTV corrompida (ajustes de denoise, estabilização, nitidez, etc.) |
| **Terminal (office-server)** | Busca em logs de rede (`grep`) para encontrar o IP do invasor |
| **Image Rebuilder** | Reconstrói uma imagem corrompida/embaralhada recuperada de um dispositivo móvel |
| **Laptop / Editor de texto** | Recupera um arquivo de perfil de navegador com o alias do hacker |
| **Printer / Smart Speaker / [3º dispositivo IoT]** | Interfaces físicas que precisam ser desconectadas da rede |

---

## 3. Cena inicial — Case File e tarefa dos dispositivos IoT

Ao abrir o caderno **"Case File 02 — Data Trail"** sobre a mesa, o jogador recebe, via Assistente Digital, o alerta central da missão:

![Mesa com o Case File, etiqueta de evidência e mensagem do Assistente Digital](./screenshots_snow_trail/00_Intro_CaseFile_Desk_DigitalAssistant.png)

```
Digital Assistant:
"Oh no! That last email was sent by the hacker. They've taken control of most
of the devices, and they can still reach anything connected to the network.

Find the three IoT devices (Internet of things) in the office and disconnect
them quick!

IoT devices do one specific job and connect to Wi-Fi, don't confuse them
with embedded devices that don't need a connection to the office network."
```

Essa dica é fundamental: nem todo dispositivo "inteligente" do escritório é um alvo — a investigação precisa diferenciar dispositivos **IoT reais** (que se conectam à rede Wi-Fi do escritório e podem ser usados pelo invasor para manter persistência) de **dispositivos embarcados comuns** (que possuem um microcontrolador, mas não dependem de conexão de rede para funcionar — como um relógio digital de mesa).

---

## 4. Pista 1 — Reparo do vídeo de CCTV (Video Processor)

A primeira pista chega ao Case File como um arquivo de vídeo corrompido da câmera de segurança do escritório. Usando a ferramenta **Video Processor**, o jogador ajusta parâmetros de restauração (Denoise, Stabilization, Sharpness, Contrast, Exposure, Artifact Removal, Frame Repair) até a barra de reparo atingir 100%:

![Reparo do vídeo da câmera CAM 07 - OFFICE no Video Processor](./screenshots_snow_trail/01_Clue1_VideoProcessor_CCTV_Repair.png)

```
Câmera:      CAM 07 - OFFICE
Timestamp:   2026-12-01 05:43:27
Resolução:   1920x1440 (4:3)
Frame Rate:  29.97 FPS
Codec:       H.264 (8-bit)
Duração:     00:00:29:22 (892 frames)
Status:      Repair complete → Added to case file ✔
```

O vídeo restaurado mostra uma silhueta mexendo em uma das estações de trabalho do escritório, exatamente às **05:43:27** da madrugada de 1º de dezembro de 2026 — horário que se torna a chave de busca para a próxima pista.

> **Pista 1 — Evidência:** vídeo da CAM 07 (escritório) restaurado, com timestamp `2026-12-01 05:43:27` confirmando o horário exato da invasão física/lógica.

---

## 5. Pista 2 — Busca no log de rede (Terminal do servidor)

Com o horário exato do incidente em mãos, o Assistente Digital orienta a próxima tarefa — **Task 2: Search the network log**:

```
Digital Assistant:
"Search the office network's visitor record and find the IP address the
hacker connected from. This record is kept on the computer that manages
the office network. It has to stay on day and night to catch every
connection."
```

No terminal do `office-server`, após uma dica do próprio sistema ("servers store data and serve it to other machines; they are not designed for reviewing footage — look for a desk machine with serious graphics power"), o jogador filtra o log de rede pelo horário identificado no vídeo (`05:43`):

![Terminal do office-server buscando pelo IP do hacker no log de rede](./screenshots_snow_trail/02_Clue2_Terminal_NetworkLog_HackerIP.png)

```bash
sysadmin@office-server:~$ grep "05:43" /var/log/network.log
[✓] Retrieving network logs
[✓] Processing network logs

Hacker IP: 197.45.82.16
```

> **Pista 2 — Evidência:** endereço IP de origem do invasor: **`197.45.82.16`** (coincide com o horário `05:43` extraído do vídeo da CAM 07).

---

## 6. Pista 3 — Recuperação do perfil de navegador (Laptop)

A terceira tarefa — **Task 3: Recover browser profile** — pede para levar um laptop próprio (com bateria portátil) até o computador danificado na sala de reuniões e vasculhar os arquivos recuperados em busca do alias do invasor:

```
Digital Assistant:
"A damaged computer from the breach is in the meeting room. It cannot be
moved. Bring a portable computer with its own battery, connect it to the
damaged case, and search the evidence files for the hacker's alias."
```

Entre os arquivos recuperados (ícones roxos na barra de tarefas do laptop), o arquivo `evidence_alias.txt` contém o perfil do suspeito extraído do sistema comprometido:

![Laptop exibindo o arquivo evidence_alias.txt com o alias do hacker](./screenshots_snow_trail/03_Clue3_Laptop_BrowserProfile_HackerAlias.png)

```
*** EVIDENCE FILE: SUSPECT PROFILE ***
========================================

Case ID        : BR-2047
Date           : 01-12-2026
Source         : Recovered from compromised system
Recovered By   : Forensics Unit 7

SUMMARY
This file contains profile data extracted from the local system.
Review user identity and related details below.
----------------------------------------

Hacker Alias: GBies
----------------------------------------
```

> **Pista 3 — Evidência:** alias do invasor identificado como **`GBies`**.

---

## 7. Pista 4 — Reconstrução da imagem corrompida (Image Rebuilder)

A quarta tarefa — **Task 4: Restore evidence image** — envia ao Case File uma imagem embaralhada recuperada de um dispositivo móvel, que precisa ser processada em um computador com bom poder gráfico (para não superaquecer):

```
Digital Assistant:
"The attached file contains a scrambled image. Rebuild it on a device that
can handle heavy processing without overheating, then inspect the image to
find where it was taken."
```

No **Image Rebuilder**, após a validação de assinatura do arquivo, estrutura, blocos de dados e recuperação de imagem (todos "Valid"), a imagem reconstruída revela um **mapa** da região em torno da cidade onde o incidente ocorreu:

![Image Rebuilder reconstruindo o mapa da cidade de Wareville](./screenshots_snow_trail/04_Clue4_ImageRebuilder_Wareville_Map.png)

```
File Name:   IMG_7783.jpg
Resolução:   4032 x 3024
Tamanho:     2.18 MB
Origem:      Recovered from mobile device
Status:      Repair finished successfully → Added to case file ✔
```

O mapa reconstruído mostra claramente, no centro da imagem, o nome da localidade: **Wareville**, cercada por bairros/distritos como *North Wareville, Old Town, Riverbend, Westhaven, East Hollow, Oakwood*, entre outros, e cortada pelo rio *Nieuwe Maas* — confirmando que o incidente (e, possivelmente, a origem do próprio invasor) está localizado nessa cidade.

> **Pista 4 — Evidência:** imagem de mapa reconstruída aponta para a cidade de **Wareville** como o local relevante da investigação (origem/base do invasor).

---

## 8. Pista 5 — Consolidação do Case File

Com as quatro evidências técnicas em mãos (horário exato do incidente, IP do invasor, alias do invasor e a localização geográfica associada ao ataque), a quinta e última pista corresponde à **conclusão lógica do caso**: o Assistente Digital sinaliza que o próprio e-mail mais recente recebido na caixa de entrada foi enviado pelo hacker, usando esse controle remoto para tentar manter acesso à rede do escritório através dos dispositivos IoT comprometidos — fechando o ciclo investigativo e liberando a tarefa final de contenção (Task 5), descrita a seguir.

> **Pista 5 — Conclusão:** o invasor identificado (alias `GBies`, IP `197.45.82.16`, ativo às `05:43:27` de 01/12/2026, com rastro geográfico em Wareville) mantém controle ativo sobre a rede do escritório através de dispositivos IoT comprometidos, que precisam ser isolados imediatamente.

---

## 9. Contenção — Identificação e desconexão dos dispositivos IoT

Seguindo a dica inicial do Assistente Digital (diferenciar dispositivos IoT reais de dispositivos embarcados sem conexão de rede), o jogador percorre o escritório desconectando, um a um, os aparelhos que realmente dependem de Wi-Fi para funcionar:

### 9.1 Alto-falante inteligente (Smart Speaker)

![Smart Speaker com streaming desabilitado após desconexão](./screenshots_snow_trail/05_IoT_SmartSpeaker_Disconnected.png)

```
Status:  Streaming disabled / DISCONNECTED
Painel:  "1/3 devices disconnected"

Digital Assistant:
"Well done. The smart speaker is an IoT device. It's always connected to
the internet, that's how it..."
```

O alto-falante inteligente depende de conexão constante à internet para transmitir áudio/streaming, caracterizando-o como o **primeiro dispositivo IoT** confirmado e desconectado.

### 9.2 Impressora de rede (Printer)

![Impressora desconectada com sucesso — todos os dispositivos isolados](./screenshots_snow_trail/06_IoT_Printer_AllDevicesDisconnected.png)

```
Tela:    "Disconnected successfully — This device is no longer connected to the network"
Painel:  "3/3 devices disconnected"
```

A impressora de rede do escritório, acessível via Wi-Fi para impressão/scan remoto, é confirmada como mais um dos dispositivos IoT comprometidos. Com a impressora desconectada, o painel superior confirma **3/3 devices disconnected** — ou seja, os três dispositivos IoT da rede do escritório (incluindo o alto-falante inteligente, a impressora e um terceiro aparelho identificado durante a varredura do escritório) foram isolados com sucesso, cortando o acesso remanescente do invasor **`GBies`** à rede da TBFC.

### 9.3 Distrator identificado — Relógio digital

Conforme alertado pelo próprio Assistente Digital durante a varredura:

```
Digital Assistant:
"The digital clock has a small computer inside with one purpose: keeping
time. It doesn't connect to the network, so there's nothing to disconnect."
```

O relógio digital de mesa, apesar de possuir um microcontrolador embarcado, **não** se conecta à rede Wi-Fi do escritório — servindo apenas como pegadinha (distrator) para testar a compreensão do jogador sobre a diferença entre "dispositivo embarcado" e "dispositivo IoT".

---

## 10. Linha do tempo consolidada do incidente

```
05:43:27 (01/12/2026)  →  Invasor acessa fisicamente/logicamente a estação de trabalho
                           gravada pela CAM 07 (escritório), origem: IP 197.45.82.16
        │
        ▼
Pós-invasão            →  Alias do invasor "GBies" extraído de arquivo de perfil de
                           navegador recuperado do sistema comprometido
        │
        ▼
Análise geográfica     →  Imagem corrompida reconstruída aponta para a cidade de
                           Wareville como local associado ao incidente
        │
        ▼
Persistência            →  Invasor mantém acesso via dispositivos IoT da rede do
                           escritório (alto-falante inteligente + impressora + 1 outro)
        │
        ▼
Contenção               →  3/3 dispositivos IoT identificados e desconectados da rede,
                           cortando o acesso remanescente do invasor
```

---

## 11. Quadro-resumo de evidências coletadas

| Pista | Fonte da evidência | Achado |
|---|---|---|
| 1 | Vídeo CCTV (CAM 07 - OFFICE) restaurado no Video Processor | Timestamp do incidente: `2026-12-01 05:43:27` |
| 2 | Log de rede do `office-server` (`grep "05:43" /var/log/network.log`) | IP do invasor: `197.45.82.16` |
| 3 | Arquivo `evidence_alias.txt` recuperado via laptop portátil | Alias do invasor: `GBies` |
| 4 | Imagem corrompida reconstruída no Image Rebuilder | Local associado ao incidente: `Wareville` |
| 5 | Consolidação do Case File (correlação das 4 evidências) | Confirmação de persistência via dispositivos IoT comprometidos |
| — | Varredura física do escritório | Dispositivos IoT desconectados: Smart Speaker, Printer, + 1 outro dispositivo (3/3) |

---

## 12. Lições de segurança (Blue Team)

1. **Retenção e monitoramento de CCTV:** a câmera de segurança (CAM 07) foi essencial para cravar o horário exato do incidente; vídeos corrompidos/comprimidos de forma inadequada podem comprometer a cadeia de evidências e devem ser armazenados com integridade verificável (hashes).
2. **Logs de rede centralizados e sempre ativos:** o log `/var/log/network.log` do servidor que gerencia a rede do escritório ("tem que ficar ligado dia e noite para capturar cada conexão") foi decisivo para identificar o IP de origem do ataque — reforçando a importância de um SIEM/coletor de logs com alta disponibilidade.
3. **Perfis de navegador como fonte forense:** artefatos de perfil de navegador recuperados de sistemas comprometidos podem conter aliases, cookies de sessão e histórico que ajudam a atribuir um ataque a um ator específico.
4. **Segmentação de rede para dispositivos IoT:** impressoras, alto-falantes inteligentes e demais dispositivos conectados via Wi-Fi deveriam estar isolados em uma VLAN própria, sem acesso direto à rede corporativa, evitando que um invasor os utilize como ponto de persistência após o incidente inicial.
5. **Diferenciação entre IoT e dispositivos embarcados:** nem todo hardware com um microcontrolador representa risco de rede — a classificação correta (depende ou não de conectividade) evita desperdício de esforço de resposta a incidentes em ativos irrelevantes, como o relógio digital de mesa.

---

## 13. Referências

- [TryHackMe — Snow Trail](https://tryhackme.com/room/snowtrail)
