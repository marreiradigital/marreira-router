# Changelog

Tudo o que muda de relevante no Marreira Router fica registrado aqui. O formato segue o
[Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o projeto segue o
[Versionamento Semântico](https://semver.org/lang/pt-BR/). English: [CHANGELOG.md](CHANGELOG.md).

Acrescente uma linha em **Não publicado** no mesmo commit da mudança, nos dois idiomas (veja o
[CONTRIBUTING.md](CONTRIBUTING.md#before-opening-a-pull-request)). Refatoração, teste e correção que não muda nada que um
usuário ou operador enxergue não precisam de linha.

## [Não publicado]

### Adicionado
- **`MR_REDE_EDGE`**: o nome da rede Docker do Traefik usada pelo `docker-compose.edge.yml` (era fixo, `edge`), para que um
  servidor cuja rede do Traefik se chama `proxy`, por exemplo, também tenha o deploy sem queda. Vazio mantém `edge`.
- **O instalador repassa os extras do servidor**: o `scripts/instalar.sh` agora grava `MR_COMPOSE_EXTRA`, `MR_REDE_EDGE` e
  `MR_SUBREDE` no `.env.prod` que cria (recusando valor com algo além de caractere de arquivo, de rede e de sub-rede), para que
  um servidor com Traefik ou sem bloco de endereço livre no Docker instale com um comando só.
- **Abas Busca, Imagem e Vídeo no Simulador**: mande uma consulta, uma descrição de imagem ou de vídeo pelo roteador de
  verdade, com a chave escolhida, e veja as fontes, a figura ou o vídeo (ele acompanha o job sozinho e toca o arquivo quando
  fica pronto), além da conta que serviu e o tempo. Gastam do orçamento da chave e aparecem em Requisições.
- **Geração de vídeo** (OpenRouter: Veo, Sora, Seedance): `POST /v1/videos/generations` cria o job, `GET /v1/videos/{id}` o
  acompanha e `GET /v1/videos/{id}/content` baixa o arquivo. O id e os endereços são do roteador, só a chave que criou o
  vídeo o enxerga, e a chave da conta nunca vai ao cliente. Os vídeos ficam guardados por 30 dias. Tabela nova `VideoJob`
  (migração aditiva).
- **Busca na web**: `POST /v1/search` (corpo com `query`), pelo provedor que busca: Z.ai GLM (API de busca própria), Gemini,
  Antigravity, Perplexity e xAI (uma conversa com busca embutida). Passa pelo mesmo escopo da chave, rodízio, failover e
  registro de tudo; `glm/search` ou `@conta` escolhem o provedor, e chave com lista de modelos também busca.
- **Uso no tempo na página de cada chave**: as mesmas leituras (requisições, sucesso, p95, tokens, custo), o gráfico de
  cada uma e as tabelas por modelo e por rota, no período escolhido.
- **Tráfego por rota** na tela Endpoint: requisições, taxa de sucesso, falhas, tokens, custo e latência p95 de cada rota
  da API (`/v1/chat/completions`, `/v1/messages`, `/v1/audio/speech`…), com os mesmos botões de período.
- **Cartão de estatísticas em cada provedor** (por exemplo `/provedores/gcli`): requisições, taxa de falha (tentativas
  com falha ÷ tentativas, contada na conta que falhou, e não só na que acabou servindo), tokens, custo variável e latência
  p95, com o gráfico de cada um no tempo e a variação contra o período anterior, mais as tabelas por conta e por modelo.
  Tem os mesmos botões de período da Visão geral, então mostra o que o provedor processou da última hora até todo o
  histórico.
- Períodos de **30 dias**, **90 dias** e **Tudo** na Visão geral, ao lado de 1 h, 24 h e 7 dias. Eles leem um resumo diário
  novo (sucesso, falhas, tokens, custo e latência por dia, chave, conta, modelo e rota) que a retenção do registro nunca
  apaga, então "Tudo" é tudo mesmo. Nos períodos longos o p95 é aproximado (a latência fica agrupada em faixas) e o primeiro
  token é média; dias cujo registro detalhado já tinha sido apagado só têm pedidos, tokens e custo, e a tela diz desde que
  dia sucesso e latência são medidos.
- Teto de pedidos simultâneos por conta (**Editar conta → Pedidos simultâneos**, `0` = sem limite). A conta no teto sai
  da rota e o pedido vai para outra conta; sem outra, o cliente recebe `429 conta_ocupada` com `Retry-After`. A vaga
  fica presa até o fim da resposta, inclusive no stream. Serve para assinatura: um teto baixo evita o padrão de uso
  contínuo em paralelo que os provedores restringem.

### Alterado
- O aviso de risco dos provedores de assinatura agora aponta para o teto e para a chave de API como opção de menor risco.

### Corrigido
- Conectar conta com chave de API (OpenRouter, Z.AI GLM, Qwen, DeepSeek…) falhava com "pedidos simultâneos: obrigatório": o
  diálogo de conectar não mandava o teto de pedidos simultâneos, que virou obrigatório com o teto por conta. Agora ele nasce
  em `0` (sem limite), e um teste confere o que o diálogo envia contra o esquema do servidor.
- **Testar conta** num provedor sem modelo ligado (o OpenRouter nasce assim) não para mais em "Sem modelo para testar": usa um
  da lista ao vivo da conta, um grátis (`:free`) primeiro, e, se a chave for recusada, diz isso.

## [0.1.0] - 2026-12-01

Primeira versão: o roteador, o painel e a instalação de produção.

### Adicionado

**Roteamento**
- Planejador de rota com seletor, escopo, regras e estratégias, e um rastro que diz por que cada conta foi escolhida ou
  descartada.
- Combos (estágios com um modelo e suas contas), pools de contas e modelos virtuais.
- Afinidade de sessão: a conversa fica na mesma conta; o cabeçalho `X-MR-Session` define a sessão.
- `X-MR-Schema` informa se a saída em JSON schema foi garantida; a conta que não consegue garantir fica fora da rota.
- Espera por modelo: cota ou `403` num modelo põe só esse modelo em espera, a conta segue servindo os outros.
- Saúde: renovação de token em segundo plano, sondagem ativa de espera longa de `429` e de circuito aberto, leitura de
  cota e **Testar conta** no menu da conta.
- Conta sem saldo no provedor (`400` da Anthropic, `402` dos outros) sai da rota por 5 minutos com o motivo à vista, e o
  cliente recebe `402 upstream_quota` quando nenhuma outra conta responde.
- Anexo que a conta escolhida não recebe (PDF, imagem) tira a conta da rota em vez de sumir do pedido; `/v1/models` diz
  quais anexos cada modelo recebe, e o painel mostra isso em cada provedor.

**API** (`/v1`)
- Chat compatível com OpenAI, Anthropic e Gemini, além de embeddings, imagem e áudio.
- Passagem nativa da API do ElevenLabs em `/v1/elevenlabs`, com fala e transcrição pelo roteador.
- Teto de tamanho do corpo do pedido e limites por chave (requisições por minuto, tokens, simultâneas, tetos diário e
  mensal).

**Provedores**
- O motor do [9router](https://github.com/decolua/9router), copiado verbatim em `vendor/9router/`, com as correções
  nossas em patches numerados, e uma fachada tipada em `src/upstream/`.
- Login das assinaturas (OAuth) pelo painel, contas por chave de API e importação de um 9router existente pelo painel ou
  pela linha de comando.
- Buscador e testador de modelos por provedor, lixeira com desfazer nos modelos servidos, logotipo de cada provedor.
- ElevenLabs por chave de API: créditos e plano, vozes (ver, ouvir, apagar, clonar por arquivo, criar por descrição).
- Reset de limite do Codex com confirmação, e o reset do Claude à vista na conta.

**Economia de tokens**
- Compressor com política herdada e três perfis, filtros de saída de comando do RTK, resposta concisa por política, e a
  economia medida por requisição, por chave, por combo, por provedor e na Visão geral.
- Tokens de escrita de cache contados no registro e no custo.

**Painel**
- Visão geral com o mapa do tráfego, requisições com filtros, rastro e CSV, saúde das contas nas últimas 24 horas,
  simulador de rota (uma conversa de verdade pelo roteador), integrações com perfil isolado por ferramenta (inclusive o
  Gemini CLI), chaves, provedores, combos, pools, modelos, editor de regras, configurações, auditoria e convite da
  equipe por link de uso único.
- Português (Brasil) e inglês, decididos no servidor; recusas, erros e o rastro saem no idioma de quem olha.
- Navegação instantânea com esqueleto em toda tela, e o erro de uma tela não derruba o painel.

**Login e segurança**
- Primeiro acesso por token (com link pronto), trava depois de senhas erradas, autenticação em dois fatores, passkeys e
  papéis.
- Credenciais cifradas em repouso (AES-256-GCM, ligadas à conta), chaves de API guardadas como hash, segredo mascarado no
  log.
- Cabeçalhos de segurança em toda resposta; lista de IPs por chave, dizendo o motivo quando um IP é recusado.

**Produção**
- Imagem Docker, compose de produção, primeira instalação num comando, deploy sem queda atrás de um proxy reverso,
  backup validado com restauração, desligamento limpo e redefinição de senha pelo Docker.
- A CI roda typecheck, lint, testes e build a cada push e pull request.
- Uma página pública que ensina agentes de IA a usar o roteador.

### Alterado
- `403` do provedor põe a conta em espera em vez de desligá-la.
- As novas tentativas do provedor repetem na mesma conta.
- O pedido Gemini vai no envelope do Antigravity; sem stream, o cliente recebe o uso real e o raciocínio.
- Sete opções de segurança do motor que não faziam nada saíram do esquema.

### Corrigido
- Chave de API da Anthropic com crédito respondia "credit balance is too low": o motor a apresentava como Claude Code, e
  a Anthropic recusa isso para chave de API. Agora ela vai como chamada de API comum.
- PDF não some nem vira texto quando o pedido troca de formato; o Codex o recebe como `input_file`.
- Endurecimento de uma varredura de segurança: endereço de provedor não aponta mais para dentro do servidor, faixa de IP
  malformada não libera mais todos os endereços, a contagem de senhas erradas é atômica, o token do convite vai no
  fragmento da URL, o `curl` copiável do simulador não executa mais o que a URL trouxer, e o log mascara cookie e
  `x-api-key`.
- Várias falhas do painel: botão preso em "Salvando", tela de combos que quebrava ao trocar a estratégia, pool que ficava
  vazio ao remover a única conta, e respostas `500` para parâmetros de busca ou cabeçalhos `Origin` estranhos.

[Não publicado]: https://github.com/marreiradigital/marreira-router/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/marreiradigital/marreira-router/releases/tag/v0.1.0
