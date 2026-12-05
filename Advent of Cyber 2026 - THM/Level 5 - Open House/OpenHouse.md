# Writeup — Open House (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Open House](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy) — Advent of Cyber 2026, Dia 5 |
| **Categoria** | OSINT / Reconhecimento Web |
| **Ferramenta principal** | Navegador (Firefox) e leitor de metadados (ExifTool) |
| **Alvo analisado** | `10.65.149.89` — site "The Wareville Gazette" |
| **Ameaça identificada** | Exposição de identidades internas via pasta não listada e metadados de documento |
| **Autor** | Mauricio Robert — CypherBaron |
| **Data do incidente** | Não se aplica (investigação OSINT) |

---

## 1. Contexto do incidente

Um e-mail de phishing incomodou McSkidy a manhã toda: não era um golpe genérico, e sim um ataque **personalizado para cada pessoa de Wareville**. A padeira recebeu uma mensagem citando sua própria padaria pelo nome; o capitão do porto, mencionando o barco que ele possui. A cidade inteira caiu porque cada e-mail parecia escrito por alguém que realmente a conhecia.

McSkidy está convencida de que ninguém invadiu nada para aprender tudo isso — a cidade simplesmente **entregou essas informações aos poucos**, página por página, post por post, sem perceber. Para confirmar, ela abre o navegador e passa a investigar Wareville do mesmo jeito que um atacante faria: começando pelo **OSINT**.

![TryHackMe - Contexto e objetivos da investigação](./images/History.png)

Os objetivos da sala são entender o que é OSINT e por que atacantes começam por ele, encontrar páginas que o site não pretendia que fossem visitadas, ler detalhes ocultos dentro de um arquivo e seguir um nome de usuário até a pessoa por trás dele.

A página inicial do alvo é o jornal local, **The Wareville Gazette**, com notícias sobre a cidade — inclusive uma manchete que confirma o episódio do e-mail em massa:

![Navegador - Página inicial do The Wareville Gazette](./images/Website.png)

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Navegador (Firefox) | Navegação manual pelo site, incluindo `/robots.txt` e `/archive/` |
| ExifTool | Extração dos metadados do PDF "Annual Report 2025" |

---

## 3. Respostas das perguntas

### Pergunta 1 — Qual é o nome do arquivo que diz aos motores de busca quais páginas pular?

Todo site convencional guarda, na raiz, um arquivo que instrui crawlers de busca sobre o que indexar ou ignorar: o **`robots.txt`**. Acessando `http://10.65.149.89/robots.txt`:

![Navegador - Conteúdo do robots.txt](./images/Robots_txt.png)

```
User-agent: *
Allow: /
Disallow: /archive/
```

A diretiva `Disallow: /archive/` sinaliza — sem querer — que existe uma pasta `/archive/` que o site prefere manter fora dos resultados de busca, mas que continua publicamente acessível a quem souber o caminho.

> **Resposta:** `robots.txt`

---

### Pergunta 2 — Qual nome de usuário está armazenado nos metadados do relatório?

Visitando diretamente `/archive/`, a página revela um **"Contributor Archive"**: uma referência interna da redação, com os apelidos (*byline handles*) usados no sistema de texto e em documentos arquivados — não vinculada ao site público:

![Navegador - /archive/ com os apelidos da redação e o link do relatório](./images/Collaborator.png)

```
Contributor Archive
Internal reference for the newsdesk. Byline handles are used in the
copy system and on filed documents. Not linked from the public site.

mholloway   — Marguerite Holloway, editora desde 2011
jfrostwood  — Jamie Frostwood, na redação desde 2019
pdanniston  — Priya Danniston, cobre o porto
amarchetti  — Ade Marchetti, cobre negócios

Filed documents
Annual Report 2025 (PDF)
```

O PDF linkado nessa mesma pasta (`WarevilleGazetteAnnualReport2025.pdf`) foi baixado e analisado com **ExifTool**:

![Terminal - exiftool no PDF do relatório anual, revelando o Author](./images/Reports_Metadata.png)

```
$ exiftool WarevilleGazetteAnnualReport2025.pdf
File Name          : WarevilleGazetteAnnualReport2025.pdf
Author             : jfrostwood
Create Date        : 2025:11:14 09:42:17+00:00
Creator            : Microsoft Word
Producer           : Microsoft Word
Subject            : Circulation and readership review
Title              : The Wareville Gazette - Annual Report 2025
```

O campo **Author** do documento, preenchido automaticamente pelo Microsoft Word a partir do perfil de quem o editou, guarda o nome de usuário **jfrostwood** — o mesmo handle já visto na página `/archive/`.

> **Resposta:** `jfrostwood`

---

### Pergunta 3 — A qual membro da equipe do Gazette pertence esse nome de usuário?

A página pública `/archive/` já associava o handle **jfrostwood** a "Jamie Frostwood", mas a confirmação final vem da página oficial da equipe, `/staff.html` ("Our Team"), que lista nome completo, cargo e e-mail de cada jornalista:

![Navegador - Página "Our Team" com Jamie Frostwood destacado](./images/Collaborator_Name.png)

```
NAME              ROLE                 EMAIL
Jamie Frostwood   Features Editor      jamie.frostwood@gazette.thm
```

A correlação entre o apelido interno (`jfrostwood`), os metadados do PDF e o nome completo na página da equipe confirma a identidade por trás do documento.

> **Resposta:** `Jamie Frostwood`

---

## 4. Cadeia de ataque (Kill Chain)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. RECONHECIMENTO PASSIVO / OSINT (T1593.002)                              │
│    └─ Site público "The Wareville Gazette" (10.65.149.89) navegado         │
│       como um atacante faria, sem exploração ativa                         │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 2. DESCOBERTA DE CAMINHOS OCULTOS (T1595.003)                              │
│    └─ /robots.txt lista "Disallow: /archive/" — uma pasta que o site       │
│       pede para motores de busca ignorarem, mas que continua acessível     │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 3. COLETA DE IDENTIDADES INTERNAS (T1589.003)                              │
│    └─ /archive/ expõe um "Contributor Archive" com os apelidos             │
│       (handles) usados internamente pela redação: mholloway,               │
│       jfrostwood, pdanniston, amarchetti                                   │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 4. EXTRAÇÃO DE METADADOS (T1593.003)                                       │
│    └─ Um PDF linkado na mesma pasta (Annual Report 2025) guarda, nos       │
│       metadados, o autor real do documento: jfrostwood                     │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────────┐
│ 5. CORRELAÇÃO DE IDENTIDADE (T1589.001 / T1589.002)                        │
│    └─ O handle jfrostwood é cruzado com a página pública "Our Team",       │
│       revelando a pessoa por trás dele: Jamie Frostwood                    │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Quadro-resumo de respostas

| # | Pergunta | Resposta |
|---|---|---|
| 1 | Arquivo que diz aos motores de busca quais páginas pular | `robots.txt` |
| 2 | Nome de usuário nos metadados do relatório | `jfrostwood` |
| 3 | Membro da equipe do Gazette dono desse nome de usuário | `Jamie Frostwood` |

---

## 6. Indicadores de Comprometimento (IOCs)

| Tipo | Valor |
|---|---|
| Host | `10.65.149.89` — site "The Wareville Gazette" |
| Caminho exposto | `/robots.txt` → aponta `Disallow: /archive/` |
| Caminho exposto | `/archive/` — página de referência interna, não vinculada ao site público |
| Arquivo | `WarevilleGazetteAnnualReport2025.pdf` — metadado `Author: jfrostwood` |
| Identidade correlacionada | `jfrostwood` → Jamie Frostwood, Features Editor (`jamie.frostwood@gazette.thm`) |

---

## 7. Mapeamento MITRE ATT&CK

| Técnica | ID | Evidência |
|---|---|---|
| Search Victim-Owned Websites | T1594 | Navegação pelo site público do Gazette |
| Search Open Websites/Domains | T1593.002 / T1593.003 | Localização de `robots.txt` e extração de metadados do PDF |
| Active Scanning: Wordlist Scanning | T1595.003 | Descoberta de `/archive/`, pasta não linkada e desindexada |
| Gather Victim Identity Information: Identities | T1589.003 | Lista de apelidos internos da redação em `/archive/` |
| Gather Victim Identity Information: Employee Names | T1589.003 | Correlação do apelido com o nome completo via `/staff.html` |

---

## 8. Referências

- [TryHackMe — Open House](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy)
- [MITRE ATT&CK — T1594 Search Victim-Owned Websites](https://attack.mitre.org/techniques/T1594/)
- [MITRE ATT&CK — T1593 Search Open Websites/Domains](https://attack.mitre.org/techniques/T1593/)
- [MITRE ATT&CK — T1595.003 Wordlist Scanning](https://attack.mitre.org/techniques/T1595/003/)
- [MITRE ATT&CK — T1589.003 Employee Names](https://attack.mitre.org/techniques/T1589/003/)

---
