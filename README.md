# Central Macatuba — GitHub Pages (namespace)

Este repositório é o dono do namespace GitHub Pages da organização, `centralmacatuba.github.io`. Ele **não** é mais um site institucional: desde 26/12/2026 a raiz apenas redireciona para o site principal.

## O que este repo faz hoje

- `index.html` — página mínima de redirect para <https://centralmacatuba.qzz.io/> (meta refresh, canonical para o domínio principal, link visível de fallback). O catálogo institucional que existia aqui foi aposentado para não divergir do site principal; o conteúdo antigo permanece no histórico do git.
- `assets/` — mantido porque o favicon do redirect e referências antigas podem apontar para ele.

## Por que o host continua existindo

Subcaminhos de outros repositórios da organização são publicados neste mesmo host e não podem quebrar, por exemplo:

- `centralmacatuba.github.io/api-publica-docs/` — documentação da API pública
- `centralmacatuba.github.io/websocket-monitor/` — réplica do monitor de WebSocket
- `centralmacatuba.github.io/servicos-jogos/` — páginas dos jogos

Mexer na raiz deste repo não afeta esses subcaminhos. Não apague este repositório nem renomeie o namespace sem migrar antes quem depende dele.

## Espelhos

Este repo também é a origem das implantações espelho em `centralmacatuba.vercel.app` e `centralmacatuba.pages.dev`; com o redirect na raiz, elas passam a redirecionar para o site principal também.

## Declaração institucional

A Central Macatuba é um projeto independente desenvolvido pelo Desenvolvedor EE (DevEE), sem vínculo com a Prefeitura Municipal de Macatuba e não é um canal oficial da administração municipal. O módulo SOS não é serviço de atendimento ou despacho de emergência e não recebe chamadas emergenciais; em emergência, ligue 190, 193 ou 192.
