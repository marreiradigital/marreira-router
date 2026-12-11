# Marreira Router

[English](README.md) · **Português (Brasil)**

Roteador de IA self-hosted: **um endpoint compatível com OpenAI, Anthropic e Gemini** que distribui as requisições entre
várias contas de vários provedores (assinaturas OAuth, chaves de API, modelos locais), com pools de contas, combos por
estágios, chaves com escopo por conta e o rastro de cada decisão.

![Visão geral: o que pede atenção, mapa do tráfego, cotas e economia](docs/img/pt-BR/overview.png)

## O que ele faz

| | |
|---|---|
| **Um endereço para toda ferramenta** | Claude Code, Codex, OpenCode, Cursor, Cline, Gemini CLI e qualquer SDK. O pedido entra num formato e sai no do provedor, com streaming |
| **Várias contas por provedor** | Pools, etiquetas, prioridade, peso, afinidade de sessão e oito estratégias de escolha (pela cota, prioridade, rodízio, rodízio com peso, menos usada, menor latência, menor custo, aleatória) |
| **Combos** | Um nome que o cliente chama como modelo, com uma linha de estágios por trás: cada portão diz por que motivo o pedido passa ao próximo (cota, 5xx, tempo, contexto…) |
| **Escolher contas no pedido** | `cc/claude-opus-5-5@principal`, `gpt-5.5@tag:time`, `dev-pesado@!pessoal`, se a chave permitir |
| **Chaves com escopo** | Quais contas, modelos e combos, requisições e tokens por minuto, simultâneas, teto por dia e por mês, IPs liberados, validade, rotação com janela de troca |
| **Rastro de cada decisão** | Quem pediu, por onde foi, por que cada conta ficou fora, o que falhou e quanto custou. O conteúdo da conversa nunca é guardado |
| **Números por período** | A Visão geral, cada provedor, cada rota da API e cada chave mostram requisições, sucesso, falhas, tokens, custo e p95 de 1 h, 24 h, 7 dias, 30 dias, 90 dias ou todo o histórico. Os três últimos leem um resumo diário que a retenção do registro nunca apaga (o p95 é aproximado ali; dia cujo registro detalhado já foi apagado só tem pedidos, tokens e custo) |
| **Economia de tokens** | Um compressor de saídas de ferramenta que respeita o cache de prompt do provedor e mede o que economizou. Ver [Economia de tokens](#economia-de-tokens) |
| **Saúde** | Disjuntor, espera por modelo, conta sem saldo no provedor (a Anthropic avisa com 400) sai da rota até o crédito entrar, teto de pedidos simultâneos por conta (o excedente vai para outra conta), leitura de cota, renovação de token antes de vencer, sondagem das contas que falharam |
| **Resets de limite** | Nas contas do Codex e do Claude, o painel mostra quantos resets de limite há e a validade. No Codex, um botão com confirmação usa um (nunca sozinho), tira a conta da espera e relê a cota; no Claude, um atalho leva ao site, onde o reset é usado |
| **Regras** | Muda a rota pelo cliente, modelo, tamanho, horário, imagem ou orçamento, sem mexer no cliente |
| **Painel seguro** | Verificação em duas etapas, chaves de acesso (passkeys), papéis, auditoria, credenciais cifradas |
| **Dois idiomas** | Painel, erros da API e a skill para agentes em português e em inglês |

<table>
<tr>
<td><img src="docs/img/pt-BR/combo.png" alt="Construtor de combo: estágios e portões"></td>
<td><img src="docs/img/pt-BR/request.png" alt="Uma requisição: rota, tentativas, rastro e compressão"></td>
</tr>
<tr>
<td><img src="docs/img/pt-BR/key.png" alt="Chave: escopo, limites e segurança"></td>
<td><img src="docs/img/pt-BR/providers.png" alt="Provedores e contas"></td>
</tr>
</table>

## Instalar (Docker)

Precisa de Docker com Compose v2. Num servidor ou na sua máquina (no Windows, pelo Git Bash ou WSL):

```bash
git clone https://github.com/marreiradigital/marreira-router.git
cd marreira-router
bash scripts/instalar.sh
```

O script pergunta o endereço público (use `http://localhost:20140` para testar na sua máquina), gera a senha do banco e a
chave-mestra do cofre no `.env.prod`, constrói as imagens, aplica as migrações, sobe a app e mostra o link do **primeiro
acesso**. Sem terminal: `MR_URL_PUBLICA=https://router.exemplo.com bash scripts/instalar.sh`. Em servidor com Traefik (veja
[Produção](#produção)), as mesmas variáveis do `.env.prod` podem ir junto: `MR_COMPOSE_EXTRA`, `MR_REDE_EDGE` e `MR_SUBREDE`.

Não existe senha padrão. O link do primeiro acesso leva um token de uso único; é lá que nasce a conta de proprietário, já
com os códigos de recuperação e o app autenticador.

> Guarde uma cópia da `MR_MASTER_KEY` **fora do servidor**. Sem ela, nem o backup abre as credenciais das contas.

Próximos passos no painel: **Provedores e contas** (conecte uma conta, ou importe de um 9router em Configurações →
Importar), **Chaves de API** (crie uma chave) e **Integrações** (o perfil pronto para colar na sua ferramenta).

## Conectar suas ferramentas

A tela **Integrações** gera um perfil isolado para cada ferramenta (pasta própria em `~/.marreira/<ferramenta>`): a sua
configuração global nunca é tocada. Na mão, é isto:

| Ferramenta | Endereço | Chave |
|---|---|---|
| Claude Code | `ANTHROPIC_BASE_URL=https://router.exemplo.com` | `ANTHROPIC_AUTH_TOKEN=mr_live_…` |
| Codex CLI | um `model_provider` com `base_url = "https://router.exemplo.com/v1"` e `wire_api = "responses"` | a variável do `env_key` |
| Cursor, Cline, Roo, Continue, Kilo, SDKs OpenAI | `https://router.exemplo.com/v1` | `mr_live_…` |
| Gemini CLI | `GOOGLE_GEMINI_BASE_URL=https://router.exemplo.com`, com `security.auth.selectedType` = `gemini-api-key` no `settings.json` dele (sem isso o `gemini -p` recusa) | `GEMINI_API_KEY=mr_live_…` |
| SDK do Google | `https://router.exemplo.com` (sem `/v1`) | `x-goog-api-key: mr_live_…` |
| SDK do ElevenLabs | `https://router.exemplo.com/v1/elevenlabs` | `xi-api-key: mr_live_…` |

```bash
curl https://router.exemplo.com/v1/chat/completions \
  -H "Authorization: Bearer $MR_KEY" -H "content-type: application/json" \
  -d '{"model": "dev-pesado", "messages": [{"role": "user", "content": "Olá"}]}'
```

Um agente de IA aprende a usar o roteador sozinho: `GET /skill.md` é uma skill pública, no formato SKILL.md.

## Endpoints

| Rota | O que é |
|---|---|
| `POST /v1/chat/completions` | formato OpenAI (Cursor, Cline, SDKs OpenAI) |
| `POST /v1/messages` | formato Anthropic (Claude Code) |
| `POST /v1/messages/count_tokens` | estimativa local de tokens |
| `POST /v1/responses`, `/v1/responses/compact` | Responses API (Codex) |
| `GET /v1/models` | só o que a chave pode chamar e que tem conta servindo agora; formato Anthropic com `anthropic-version`. Cada item tem `attachments`: para `image`, `pdf` e `audio`, os formatos de API por onde o anexo chega (`chat_completions`, `responses`, `messages`, `gemini`; vazio = não chega) |
| `POST /v1/embeddings`, `/v1/images/generations` | vetores e imagem, pelo provedor que faz o serviço (modelo com prefixo: `openai/text-embedding-3-small`) |
| `POST /v1/audio/speech`, `/v1/audio/transcriptions` | fala (TTS) e transcrição (STT, `multipart/form-data`). ElevenLabs: `el/eleven_v4` com o id da voz em `voice`, `el/scribe_v1` |
| `POST /v1/search` | busca na web: corpo com `query` (e `max_results`, `search_type`, `country`, `language`, `time_range`). Sem `model`, atende a primeira conta da rota que busque; `glm/search`, `pplx/search` escolhem o provedor. Z.ai GLM, Gemini, Antigravity, Perplexity e xAI |
| `POST /v1/videos/generations`, `GET /v1/videos/{id}`, `GET /v1/videos/{id}/content` | vídeo, um job assíncrono: cria com `prompt` e `model` com o provedor na frente (`openrouter/google/veo-3.1`), consulta até `completed` e baixa. O `id` e os endereços são do roteador (nunca os do provedor), só a chave que criou o vídeo o enxerga, e a chave da conta não sai do roteador. OpenRouter |
| Qualquer método em `/v1/elevenlabs/{caminho da API}` | API nativa do ElevenLabs, como veio. A chave precisa do nível "Só gerar" ou "Tudo". WebSocket não passa |
| `POST /v1beta/models/{modelo}:generateContent` | formato Gemini; também `:streamGenerateContent` e `:countTokens` |
| `GET /api/health` | público e sem cache: `{"status":"ok","db":"up","uptime":…,"timestamp":…}`, 200 ou 503 |
| `GET /skill`, `GET /skill.md` | públicos: a skill para agentes. Idioma: `?lang=en` ou `?lang=pt-BR`, senão o `Accept-Language`, senão o da instância |

Todo `/v1/*` e `/v1beta/*` exige a chave do roteador (`Authorization: Bearer mr_live_…`, `x-api-key`, `x-goog-api-key` ou
`xi-api-key`). Pedido sem `stream` responde JSON.

| Cabeçalho | Sentido | O que faz |
|---|---|---|
| `X-MR-Accounts` / `X-MR-Exclude` | pedido | contas a usar / tirar (mesmo efeito de `modelo@conta` e `@!conta`; exige a chave permitir) |
| `X-MR-Strategy` | pedido | troca a estratégia de escolha (exige a chave permitir) |
| `X-MR-Session` | pedido | qual conversa é esta (`repo-api#feat-42`): mantém na mesma conta. Sem ele, vale a sessão que o cliente já manda |
| `X-MR-Compress: off` | pedido | desliga a compressão e a resposta concisa neste pedido (só desliga) |
| `X-MR-Dry-Run: 1` | pedido | devolve o plano (estágios, candidatas, excluídas com motivo) sem chamar provedor. Exige o diagnóstico na chave |
| `X-MR-Explain: 1` | pedido | devolve o rastro da decisão em `X-MR-Trace` e o tempo de cada fase em `Server-Timing`. Exige o diagnóstico na chave |
| `X-MR-Request-Id` | resposta | id do registro da requisição |
| `X-MR-Served` | resposta | conta e modelo que serviram (`cc@principal claude-opus-5-5`): troca de modelo nunca é silenciosa |
| `X-MR-Route` / `X-MR-Attempts` | resposta | combo e estágio (`dev-pesado#2`) / quantas tentativas |
| `X-MR-Schema` | resposta | `nativo` em pedido com JSON schema: foi no campo de saída estruturada do provedor. Conta que não garante o schema fica fora da rota; se nenhuma garante, a resposta é 400 |

**Anexos.** Imagem, PDF/arquivo ou áudio só vão para uma conta que de fato os receba pelo formato de API que você usa:
o motor apaga o que a tabela de modelos dele não declara, e algumas conversões de formato perdem o arquivo. Essas contas
ficam fora da rota, com o motivo no rastro; se nenhuma recebe, a resposta é 400 `anexo_sem_suporte`. Anexo no histórico
da conversa também conta. Na passagem nativa (Claude Code numa conta Claude, Codex CLI numa conta Codex) o corpo vai como
veio. Não há envio por `file_id` (`/v1/files`): o conteúdo vai no próprio pedido.

## Economia de tokens

O compressor troca **saída de ferramenta** (terminal, busca, JSON) por um texto menor antes de mandar o pedido, e mede
quanto economizou. Nasce desligado. Os mesmos bytes saem em todo turno da conversa, então o cache de prompt do provedor
continua valendo. Leitura de arquivo nunca é mexida: o agente edita a partir dela.

| Escolha | Valores |
|---|---|
| Compressão | `desligada`, `observar` (calcula e grava, o pedido vai como veio), `aplicar` |
| Perfil | `seguro` (nenhuma informação some), `equilibrado` (+ resumo de git diff, git log, grep, find e ls), `agressivo` (+ corte do meio de saída com 250 linhas ou mais) |
| Resposta concisa | `desligada`, `leve`, `média`, `forte`: uma instrução a mais no system, reduz a saída |

A base fica em **Endpoint → Economia de tokens**; provedor, combo e chave podem ter a própria, e a mais específica manda
(chave > combo > provedor > instância). Comece em `observar` numa chave e veja na Visão geral quanto economizaria. O que
aconteceu em cada pedido está na gaveta da requisição e no CSV.

## Idiomas

O painel sai em **português (Brasil)** e em **inglês**. Quem decide, em ordem:

| Ordem | De onde vem | Onde muda |
|---|---|---|
| 1 | a escolha da pessoa neste navegador (cookie `mr-idioma`) | menu da conta, paleta (Ctrl+K) ou o rodapé das telas de entrada |
| 2 | o idioma do navegador (`Accept-Language`) | nas preferências do navegador |
| 3 | o idioma da instância | Configurações → Geral (nasce com o de quem fez o primeiro acesso) |

O que não tem ninguém olhando (rastro da decisão, auditoria gravada e as mensagens de erro de `/v1`) sai no idioma da
instância; o `error.code` é o mesmo nos dois. Para acrescentar um idioma: [CONTRIBUTING.md](CONTRIBUTING.md#languages).

## Arquitetura

```mermaid
flowchart LR
  C[Cliente<br/>Claude Code, Codex, SDK] -->|OpenAI, Anthropic, Gemini| A[src/app/api/v1]
  A --> X[src/server/proxy<br/>executor]
  X -->|planeja| E[src/engine<br/>motor de roteamento puro]
  X -->|credencial| V[(cofre<br/>Postgres)]
  X -->|traduz e chama| U[src/upstream<br/>fachada] --> N[vendor/9router]
  N --> P[Provedores]
  X -->|registro, rastro, custo| D[(Postgres)]
  PN[painel em src/app] --> S[src/server/painel] --> D
```

| Pasta | O que é | Pode importar |
|---|---|---|
| `src/engine/` | motor de roteamento puro (decisão + rastro) | nada de I/O: sem `node:*`, Prisma, Next ou `fetch` |
| `vendor/9router/` | cópia **verbatim** do motor do 9router (`open-sse` + `src/lib/oauth`) | nunca editada à mão |
| `src/upstream/` | fachada tipada e os adaptadores que o código copiado importa | `vendor/9router`, `src/server` |
| `src/server/` | banco, cofre, executor do proxy, tarefas de fundo, operações do painel | tudo |
| `src/app/` | painel e rotas da API (`/v1/*` é reescrito para `src/app/api/v1/`) | `src/server`, `src/engine` |
| `src/i18n/` | textos, um arquivo por área e idioma | — |

| Camada | Escolha |
|---|---|
| App | Next.js 16 (App Router, build com **webpack**), React 19, TypeScript estrito |
| Banco | Postgres 17 + Prisma 7 (adapter `pg`) |
| Provedores e tradução | motor `open-sse` do 9router v0.5.123, copiado em [`vendor/9router/`](vendor/9router/NOTICE.md) |
| Testes | Vitest |
| Gerenciador | pnpm 11 (Node ≥ 24.14) |

### Relação com o 9router

A tradução entre formatos (OpenAI, Anthropic, Responses, Gemini) e a chamada a cada provedor vêm do
[9router](https://github.com/decolua/9router) (MIT), copiado **sem edição** em `vendor/9router/`. Roteamento, chaves, painel,
cofre e registro são nossos. As correções ao código dele moram em [`vendor/patches/`](vendor/patches), reaplicadas pelo
script de sync:

```bash
node scripts/sync-9router.mjs --ref v0.5.124   # puxa outra versão e reaplica os patches
pnpm test && pnpm build                        # a suíte de contrato diz se o motor novo continua servindo
```

| Patch | Corrige |
|---|---|
| 001 | no stream OpenAI, o uso real (que chega depois do `finish_reason`) perdia para a estimativa de +2000 tokens |
| 002 | a estimativa de uso sai marcada como estimativa |
| 003 | caminho do worker do DeepSeek Web configurável (`DEEPSEEK_POW_WORKER_PATH`) |
| 004 | a saída estruturada (JSON schema) não some mais na tradução |
| 005 | o pedido ao provedor é cancelado quando o cliente sai ou o prazo vence |
| 006 | sem stream, o uso devolvido é o real (sem a margem de +2000) e o raciocínio do Gemini conta como saída |
| 007 | PDF não some nem vira texto na tradução entre os formatos |
| 008 | os modelos do Codex que leem imagem recebem PDF |
| 009 | no Codex, a leitura de cota e o reset vão na mesma conta da conversa |
| 010 | chave de API da Anthropic deixa de ir como Claude Code (cabeçalho beta e frase do sistema): a Anthropic respondia "credit balance is too low" a uma chave com crédito |

Vem do 9router? Configurações → Importar lê o arquivo de banco dele (prévia, escolha das contas, combos e chave nova).
Nenhum provedor é chamado, e a credencial é gravada cifrada.

## Variáveis de ambiente

| Variável | Para quê |
|---|---|
| `DATABASE_URL` | conexão do Postgres |
| `MR_MASTER_KEY` | chave-mestra do cofre (32 bytes, `openssl rand -base64 32`); sem ela o app não abre o cofre |
| `MR_URL_PUBLICA` | endereço público do painel e da API (padrão `http://localhost:20140`); base dos links, dos cookies e da passkey |
| `MR_PROXIES_CONFIAVEIS` | proxies reversos confiáveis na frente do app (padrão 0). Com 0, o IP do cliente é desconhecido e a lista de IPs de uma chave recusa tudo |
| `MR_DESTINOS_INTERNOS` | endereços internos que um provedor pode usar (servidor local: `ollama:11434,192.168.0.10`). Fora da lista, endereço de loopback, rede privada ou nome de container é recusado (SSRF) |
| `MR_DATA_DIR` | pasta de dados do motor (padrão `./data`); nunca a de um 9router instalado |
| `LOG_LEVEL` | nível do log (`info` por padrão) |

O [`.env.example`](.env.example) (desenvolvimento) e o [`.env.prod.example`](.env.prod.example) (servidor) são as listas
completas. Nenhum segredo é versionado.

## Produção

| Arquivo | O que é |
|---|---|
| [`Dockerfile`](Dockerfile) | imagem Next.js standalone em Node 24, usuário não-root; estágio `migrador` com o Prisma CLI |
| [`docker-compose.prod.yml`](docker-compose.prod.yml) | app (só em `127.0.0.1:MR_PORTA`) + Postgres 17 com volumes |
| [`scripts/instalar.sh`](scripts/instalar.sh) | primeira instalação: cria o `.env.prod` e chama o deploy |
| [`scripts/deploy.sh`](scripts/deploy.sh) | git → imagens → backup validado → migrações → app nova → health check |
| [`scripts/backup.sh`](scripts/backup.sh) | `pg_dump` validado por restauração num banco descartável; rotação por quantidade e por GB |

**Proxy reverso** (TLS e domínio): a app escuta só em `127.0.0.1`. No Caddy, `reverse_proxy 127.0.0.1:20140` já repassa o
stream sem bufferizar; no nginx, `proxy_buffering off` e `proxy_read_timeout 600s` (raciocínio longo). Com um proxy na
frente, `MR_PROXIES_CONFIAVEIS=1`.

Com **Traefik numa rede Docker externa chamada `edge`** (outro nome vai em `MR_REDE_EDGE`), ponha
`MR_COMPOSE_EXTRA=docker-compose.edge.yml` no `.env.prod`: a app entra na rede com o nome `mrouter-app`, o Traefik aponta para `http://mrouter-app:20140`, e o deploy não tem queda (a
versão nova sobe antes como ponte, com o mesmo nome, e sai depois da troca). Docker sem bloco de endereço livre
(`all predefined address pools have been fully subnetted`): acrescente `docker-compose.subrede.yml` e escolha a sub-rede em
`MR_SUBREDE`.

**Atualizar** (um comando, do seu PC):

```bash
ssh -p <porta> <usuario>@<host> "bash /srv/marreira-router/scripts/deploy.sh"
```

Ele faz `git fetch` + `git reset --hard origin/main` (mudança local no código do servidor se perde; `.env.prod`, backups e
volumes ficam) e para antes de trocar a versão se o backup não validar ou se uma migração falhar: o `prisma migrate deploy`
só aplica migrações pendentes e nunca reseta o banco. A versão anterior segue atendendo enquanto a nova é construída. No
fim, poda imagens órfãs e cache de build com mais de 7 dias.

**Migração que falhou** (erro `P3018`; os deploys seguintes param com `P3009` até resolver): corrija ou remova a migração no
repositório, marque a tentativa como desfeita e rode o deploy de novo. O backup validado dessa execução está em `backups/`.

```bash
cd /srv/marreira-router
export ENV_FILE=.env.prod; source scripts/compose.sh
dc --profile ferramentas run --rm migrar \
  ./node_modules/.bin/prisma migrate resolve --rolled-back <nome_da_migracao>
```

**Backup:** o deploy faz um antes de migrar. Para o diário, um cron no servidor:

```bash
0 7 * * * cd /srv/marreira-router && bash scripts/backup.sh >> backups/backup.log 2>&1
```

Cada backup é restaurado num banco descartável e conferido tabela a tabela antes de entrar na pasta `backups/`, com um
manifesto `.json` ao lado; a rotação guarda até 14 arquivos e 5 GB (`MANTER`, `TETO_GB`). O dump leva as credenciais das
contas cifradas: **sem a mesma `MR_MASTER_KEY` elas não abrem**. Copiar para fora da máquina é com você.

**Restaurar um backup** (troca o banco inteiro pelo do arquivo):

```bash
cd /srv/marreira-router
export ENV_FILE=.env.prod; source scripts/compose.sh  # o `dc` dos scripts, com os extras do MR_COMPOSE_EXTRA
bash scripts/backup.sh                       # rede de segurança: o estado de agora, validado
dc stop app
dc exec -T postgres dropdb -U mrouter mrouter
dc exec -T postgres createdb -U mrouter mrouter
dc exec -T postgres pg_restore -U mrouter -d mrouter --no-owner --exit-on-error < backups/mrouter-backup-<data>.dump
dc up -d app
```

**Esqueceu a senha?** Não há servidor de e-mail: use uma chave de acesso, um código de recuperação ou, com acesso ao
servidor, `bash scripts/redefinir-senha.sh <e-mail>` (pergunta a senha nova, destrava a conta e encerra as sessões dela).

## Desenvolvimento

```bash
pnpm install
cp .env.example .env  # preencha a MR_MASTER_KEY: openssl rand -base64 32
pnpm db:up            # Postgres em 127.0.0.1:55440 (docker compose)
pnpm db:migrate       # aplica as migrações e gera o client
pnpm dev              # http://localhost:20140
```

| Comando | O que faz |
|---|---|
| `pnpm verificar` | typecheck + lint + testes (o portão de cada commit). O [CI](.github/workflows/verificar.yml) roda o mesmo, mais o `pnpm build` |
| `pnpm test` | só os testes (os `*.server.test.ts` usam o banco `mrouter_teste`, criado sozinho: precisa do `pnpm db:up`) |
| `pnpm demo:semear` | popula o banco **de teste** com uma demonstração (provedores, contas, combos, chaves e ~40 requisições que passam pelo proxy real contra um provedor falso local) |
| `pnpm carga` | quanto o roteador acrescenta a um pedido, fase por fase (corpos de 50 KB, 1 MB e 5 MB, contra o provedor falso) |
| `SEED_EMAIL=… SEED_NOME=… SEED_PASSWORD=… pnpm db:seed` | só em dev, banco local: cria uma conta de proprietário sem passar pelo primeiro acesso |
| `ARQUIVO_9ROUTER=<data.sqlite> pnpm importar:9router` | prévia da importação de um 9router no banco do `.env`; com `APLICAR=1`, importa |

Antes de abrir um pull request, leia o [CONTRIBUTING.md](CONTRIBUTING.md). O que mudou em cada versão:
[CHANGELOG.pt-BR.md](CHANGELOG.pt-BR.md).

## Segurança

As credenciais são cifradas com chaves de dados por conta, embrulhadas pela chave-mestra; as chaves de API ficam guardadas só
como hash; as contas do painel têm verificação em duas etapas, chave de acesso, trava e papéis; toda mudança é auditada. Para
relatar uma falha, veja o [SECURITY.md](SECURITY.md).

**Termos dos provedores:** alguns restringem o uso da assinatura fora do aplicativo deles. Conferir os termos de cada conta
que você conecta, e as consequências de usá-la aqui, é com você.

## Licença

[MIT](LICENSE) © Paulo Marreira. O código em `vendor/9router/` é do 9router (© decolua, MIT); ver
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
