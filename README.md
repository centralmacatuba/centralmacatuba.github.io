# Central Macatuba — GitHub Pages (namespace)

Este repositório é o dono do namespace GitHub Pages da organização, `central-macatuba.github.io`. Ele **não** é mais um site institucional: desde 26/12/2026 a raiz apenas redireciona para o site principal.

## O que este repo faz hoje

- `index.html` — página mínima de redirect para <https://centralmacatuba.qzz.io/> (meta refresh, canonical para o domínio principal, link visível de fallback). O catálogo institucional que existia aqui foi aposentado para não divergir do site principal; o conteúdo antigo permanece no histórico do git.
- `assets/` — mantido porque o favicon do redirect e referências antigas podem apontar para ele.
- `firebase.json` e `.firebaserc` — publicam o mesmo `index.html` de redirect no site padrão do Firebase Hosting do projeto `centralmacatuba` (`centralmacatuba.web.app` e `centralmacatuba.firebaseapp.com`), que antes servia uma documentação antiga da API pública.
- `docs/firebase-hosting.workflow.yml` — workflow de deploy do Firebase pronto para copiar para `.github/workflows/firebase-hosting.yml` pela interface web do GitHub, com o segredo `FIREBASE_SERVICE_ACCOUNT_CENTRALMACATUBA` cadastrado neste repositório.

## Por que o host continua existindo

Subcaminhos de outros repositórios da organização são publicados neste mesmo host e não podem quebrar, por exemplo:

- `central-macatuba.github.io/api-publica-docs/` — documentação da API pública
- `central-macatuba.github.io/websocket-monitor/` — réplica do monitor de WebSocket
- `central-macatuba.github.io/servicos-jogos/` — páginas dos jogos
- `central-macatuba.github.io/cli-docs/` — documentação da CLI (redireciona para `cli.centralmacatuba.qzz.io`)
- `central-macatuba.github.io/mcp/` — documentação do MCP (redireciona para `docs.mcp.centralmacatuba.qzz.io`)
- `central-macatuba.github.io/id-docs/` — documentação do CM ID (redireciona para `docs.id.centralmacatuba.qzz.io`)
- `central-macatuba.github.io/api-sdk/` — documentação do SDK da API (redireciona para `sdk.centralmacatuba.qzz.io`)
- `central-macatuba.github.io/status/` — página de status (redireciona para `status.centralmacatuba.qzz.io`)
- `central-macatuba.github.io/status-host/` — página de status do HOST (redireciona para `status.host.centralmacatuba.qzz.io`)

Mexer na raiz deste repo não afeta esses subcaminhos. Não apague este repositório nem renomeie o namespace sem migrar antes quem depende dele.

## Espelhos

Este repo também é a origem das implantações espelho `centralmacatuba.vercel.app` (Vercel), `centralmacatuba.pages.dev` (Cloudflare Pages) e `centralmacatuba.netlify.app` (Netlify) — verificados em 26/12/2026 redirecionando para o site principal junto com a raiz. O Firebase Hosting de mesmo nome (`centralmacatuba.web.app` / `centralmacatuba.firebaseapp.com`) serve o mesmo redirect a partir de `firebase.json` neste repo — verificado em 26/12/2026 após o primeiro deploy.

## Declaração institucional

A Central Macatuba é um projeto independente desenvolvido pelo Desenvolvedor EE (DevEE), sem vínculo com a Prefeitura Municipal de Macatuba e não é um canal oficial da administração municipal. O módulo SOS não é serviço de atendimento ou despacho de emergência e não recebe chamadas emergenciais; em emergência, ligue 190, 193 ou 192.
