# Writeup — Checkmate (TryHackMe)

| Campo | Informação |
|---|---|
| **Sala** | [Checkmate](https://tryhackme.com/room/checkmate) |
| **Categoria** | OSINT / Password Attacks / Brute Force |
| **Alvo principal** | Marco Bianchi (`@marco`) — funcionário com acesso a múltiplos sistemas |
| **Hosts envolvidos** | `social.thm:5003`, `firewall.thm:5001`, `10.64.138.186:5002`, `10.64.138.186:5003`, `10.64.138.186:22`, `jobs.thm:5002` |
| **Autor** | Mauricio Robert — Faculdade Impacta |
| **Data da investigação** | 21/11/2026 |

---

## 1. Contexto do desafio

**Checkmate** é um desafio progressivo de 5 níveis (*Operation Checkmate*) em que cada senha quebrada abre o caminho para o próximo alvo. A estratégia combina **OSINT** (coleta de informações públicas sobre o funcionário "Marco Bianchi" em uma rede social fictícia), **geração de wordlists personalizadas** (CeWL a partir do site da empresa e CUPP a partir do perfil pessoal da vítima) e **ataques de força bruta/dicionário** (Hydra, Burp Suite Intruder e Hashcat) contra diferentes serviços expostos (firewall de gerência, aplicações web de login e SSH).

---

## 2. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Firefox DevTools (aba Network) | Inspeção de requisições da rede social `social.thm`, revelando o nome de um arquivo de imagem igual a um hash SHA-256 |
| CeWL | Geração de wordlist a partir das palavras do site corporativo (`jobs.thm:5002`) |
| CUPP (Common User Passwords Profiler) | Geração de wordlist personalizada a partir de dados pessoais da vítima (nome, sobrenome, apelido, data de nascimento) |
| Burp Suite (Intruder) | Ataque de força bruta HTTP contra formulário de login, usando a wordlist gerada pelo CeWL |
| THC-Hydra | Ataque de força bruta contra formulário web (`http-post-form`) e contra o serviço SSH |
| Hashcat | Quebra de hash SHA-256 (modo `-m 1400`) usando a wordlist `rockyou.txt` |

---

## 3. Fase de reconhecimento (OSINT) — a pista inicial

Antes de qualquer ataque de força bruta, a rede social fictícia `social.thm` foi analisada em busca de vazamentos de informação feitos pelo próprio alvo. No perfil de **Marco Bianchi**, uma postagem pública revela, em texto claro, a própria metodologia de criação de senhas usada por ele:

> *"My tip for strong password: I take a **company keyword**, capitalize it, then append the **year** like 2024 or any other number and an **exclamation mark**."*
> Tags da postagem: `security` `excellence` `innovation` `digital` `cloud`

Além disso, inspecionando a aba **Network** das Ferramentas de Desenvolvedor do navegador enquanto a página carrega, é possível observar que um dos recursos da página (a foto de perfil) é servido com um nome de arquivo peculiar — na verdade, um **hash SHA-256** disfarçado de nome de imagem:

![OSINT - Rede social de Marco Bianchi e descoberta do hash disfarçado de imagem](./images/Hash_to_Crack.png)

```
Arquivo:  d34a569ab7aaa54dacd715ae64953455d86b768846cd0085ef4e9e7471489b7b.png
```

Essas duas pistas — a **regra de criação de senha** ("palavra-chave da empresa capitalizada" + "ano" + "!") e o **hash escondido** — são a base para os ataques das próximas seções.

---

## 4. Nível 1 — FirewallOS (credenciais padrão de administrador)

O primeiro alvo da cadeia é o painel de gerência do firewall da empresa, em `http://firewall.thm:5001`. Ao autenticar, o navegador oferece salvar a senha utilizada — revelando que a implantação ainda está usando **credenciais padrão de fábrica**, conforme confirmado na própria seção de mensagens do sistema ("*Deployment completed with default admin credentials*"):

![Nível 1 - Login no FirewallOS com credenciais padrão](./images/Level_1.png)

```
URL:       http://firewall.thm:5001
Usuário:   admin
Senha:     12345

System Messages:
"Deployment completed with default admin credentials."
```

> **Senha do Nível 1:** `12345`

---

## 5. Nível 2 — Aplicação web (porta 5002) via Burp Suite Intruder + CeWL

O segundo serviço identificado é uma aplicação de login em `http://10.64.138.186:5002/login`. Como o painel do firewall mencionou um "portal interno de funcionários seguro" e uma vaga de emprego (job board) da empresa foi localizada em `http://jobs.thm:5002/`, essa página foi usada como fonte de palavras-chave corporativas via **CeWL**:

```bash
cewl http://jobs.thm:5002/ -d 2 -m 4 -w wordlist.txt
```

Com a wordlist corporativa gerada, o formulário de login foi atacado via **Burp Suite Intruder** (Sniper attack, usuário fixo `marco`, payload variando sobre a wordlist do CeWL). Entre as tentativas, a palavra `excellence` — uma das tags vistas na postagem de Marco no `social.thm` — retornou um código de status **302 (redirecionamento)**, diferente do `200` das demais tentativas, indicando autenticação bem-sucedida:

![Nível 2 - Burp Intruder encontrando a senha "excellence"](./images/Level_2.png)

```
POST /login HTTP/1.1
Host: 10.64.138.186:5002
...
username=marco&password=excellence

Resultado: Status 302 (sucesso) — demais tentativas retornaram 200
```

> **Senha do Nível 2:** `excellence`

---

## 6. Nível 3 — Aplicação web (porta 5003) via Hydra + CUPP (perfil pessoal da vítima)

O terceiro serviço, outro formulário de login em `http://10.64.138.186:5003`, exigia uma wordlist mais personalizada — baseada nos dados **pessoais** da vítima, e não mais em palavras corporativas. Usando o **CUPP** (`cupp -i`), foi construído um perfil com as informações coletadas sobre Marco Bianchi:

![Geração de wordlist personalizada com o CUPP](./images/Marco_Wordlist_Created.png)

```
First Name:  Marco
Surname:     Bianchi
Nickname:    marky
Birthdate:   14021995
```

Com a wordlist gerada (variações de "Bianchi" + números), o **THC-Hydra** foi utilizado em um ataque `http-post-form` contra a porta 5003, testando sistematicamente cada combinação até encontrar a senha válida:

![Nível 3 - Hydra encontrando a senha "Bianchi2495"](./images/Level_3.png)

```
[5003][http-post-form] host: 10.64.138.186   login: marco   password: Bianchi2495
1 of 1 target successfully completed, 1 valid password found
```

> **Senha do Nível 3:** `Bianchi2495`

---

## 7. Nível 4 — Quebra do hash SHA-256 (Hashcat + rockyou.txt)

Retomando a pista do hash disfarçado de nome de arquivo de imagem (`d34a569ab7aaa54dacd715ae64953455d86b768846cd0085ef4e9e7471489b7b`), encontrado na fase de OSINT no `social.thm`, o hash foi submetido ao **Hashcat** no modo `-m 1400` (SHA2-256), utilizando a wordlist padrão `rockyou.txt`:

```bash
hashcat -m 1400 hash.txt /usr/share/wordlists/rockyou.txt
```

A quebra foi concluída em segundos, revelando a senha em texto claro associada a esse hash:

![Nível 4 - Hashcat quebrando o hash SHA-256](./images/Level_4.png)

```
Hash.Mode:    1400 (SHA2-256)
Hash.Target:  d34a569ab7aaa54dacd715ae64953455d86b768846cd0085ef4e9...489b7b
Status:       Cracked

d34a569ab7aaa54dacd715ae64953455d86b768846cd0085ef4e9e7471489b7b:family
```

> **Senha do Nível 4:** `family`

---

## 8. Nível 5 — Acesso SSH final via Hydra (wordlist baseada na dica de OSINT)

Para o último nível, o alvo é o serviço **SSH** (porta 22) do mesmo host `10.64.138.186`. Em vez de uma wordlist genérica, a senha foi construída seguindo exatamente a regra que o próprio Marco Bianchi publicou em sua rede social (**palavra-chave da empresa capitalizada + ano + exclamação**), usando as tags de sua postagem (`security`, `excellence`, `innovation`, `digital`, `cloud`) combinadas com anos prováveis, formando a wordlist `wordlist_ssh.txt`.

O ataque via **THC-Hydra** contra o serviço SSH confirma a senha correta:

![Nível 5 - Hydra encontrando a senha SSH "Security2024!"](./images/Level_5.png)

```bash
hydra -l marco -P wordlist_ssh.txt ssh://10.64.138.186 -v
```

```
[22][ssh] host: 10.64.138.186   login: marco   password: Security2024!
1 of 1 target successfully completed, 1 valid password found
```

A senha `Security2024!` segue exatamente o padrão anunciado pelo próprio Marco: palavra-chave da empresa (`Security`) capitalizada + ano (`2024`) + ponto de exclamação (`!`) — fechando o ciclo investigativo com o acesso mais privilegiado da cadeia (shell SSH).

> **Senha do Nível 5:** `Security2024!`

---

## 9. Cadeia do ataque (Kill Chain)

```
┌──────────────────────────────────────────────────────────────────────────┐
│ OSINT — social.thm (perfil de Marco Bianchi)                              │
│  ├─ Regra de senha revelada: Palavra-chave empresa + Ano + "!"            │
│  └─ Hash SHA-256 disfarçado de nome de arquivo de imagem                  │
└──────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ NÍVEL 1 — FirewallOS (firewall.thm:5001)                                  │
│  Credenciais padrão de fábrica: admin / 12345                            │
└──────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ NÍVEL 2 — Login web (10.64.138.186:5002)                                  │
│  Wordlist CeWL (site de vagas jobs.thm) + Burp Intruder → "excellence"    │
└──────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ NÍVEL 3 — Login web (10.64.138.186:5003)                                  │
│  Wordlist CUPP (perfil pessoal de Marco) + Hydra → "Bianchi2495"          │
└──────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ NÍVEL 4 — Hash SHA-256 (coletado no OSINT)                                │
│  Hashcat + rockyou.txt → "family"                                        │
└──────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ NÍVEL 5 — Acesso SSH (10.64.138.186:22)                                   │
│  Wordlist baseada na regra de senha do próprio Marco → "Security2024!"    │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Quadro-resumo de respostas

| Nível | Serviço | Técnica | Senha |
|---|---|---|---|
| 1 | FirewallOS (`firewall.thm:5001`) | Credenciais padrão de fábrica | `12345` |
| 2 | Login web (`10.64.138.186:5002`) | Burp Intruder + wordlist CeWL (jobs.thm) | `excellence` |
| 3 | Login web (`10.64.138.186:5003`) | Hydra + wordlist CUPP (perfil pessoal) | `Bianchi2495` |
| 4 | Hash SHA-256 (via OSINT) | Hashcat + rockyou.txt | `family` |
| 5 | SSH (`10.64.138.186:22`) | Hydra + wordlist baseada na regra de senha do alvo | `Security2024!` |

---

## 11. Referências

- [TryHackMe — Checkmate](https://tryhackme.com/room/checkmate)
- [CeWL — Custom Word List generator](https://github.com/digininja/CeWL)
- [CUPP — Common User Passwords Profiler](https://github.com/Mebus/cupp)
- [THC-Hydra](https://github.com/vanhauser-thc/thc-hydra)
- [Hashcat](https://hashcat.net/hashcat/)

---