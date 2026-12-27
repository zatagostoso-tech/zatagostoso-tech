<div align="center">
  <img src="assets/banner.svg" alt="zata — perfil" width="100%">
</div>

<div align="center">

[site](https://zatagostoso-tech.github.io/hematite-site/) &nbsp;·&nbsp;
[hematite](https://github.com/zatagostoso-tech/hematite) &nbsp;·&nbsp;
[hematite-site](https://github.com/zatagostoso-tech/hematite-site)

<a href="https://github.com/zatagostoso-tech/hematite/releases/latest"><img src="https://img.shields.io/github/v/release/zatagostoso-tech/hematite?color=0a0a0a&labelColor=0a0a0a&label=release" height="20" alt="release"></a>
<a href="https://github.com/zatagostoso-tech/hematite/actions"><img src="https://img.shields.io/github/actions/workflow/status/zatagostoso-tech/hematite/release.yml?color=0a0a0a&labelColor=0a0a0a&label=build" height="20" alt="build"></a>

</div>

<img src="assets/stack.svg" alt="stack" width="100%">

## jarvis

assistente local por voz, rodando no Gentoo (Wayland / niri). escuta, vê a tela e executa ações tipadas — o controle do PC não passa por uma caixa-preta remota. interface V3: núcleo buraco negro 3D, menu orbital e extensões MCP.

<div align="center">
  <img src="assets/jarvis-v3/01-abertura.webp" width="49%" alt="Abertura do Jarvis V3 com o núcleo buraco negro">
  <img src="assets/jarvis-v3/02-conversa.webp" width="49%" alt="Tela de conversa e campo de entrada">
</div>
<div align="center">
  <img src="assets/jarvis-v3/03-menu.webp" width="49%" alt="Menu orbital com os seis destinos principais">
  <img src="assets/jarvis-v3/04-conexoes.webp" width="49%" alt="Órbita de conexões ativas">
</div>
<div align="center">
  <img src="assets/jarvis-v3/05-extensoes.webp" width="32%" alt="Catálogo de outras extensões MCP">
  <img src="assets/jarvis-v3/06-ajustes.webp" width="32%" alt="Ajustes de tela, voz, APIs e MCP">
  <img src="assets/jarvis-v3/07-estudio.webp" width="32%" alt="Estúdio do núcleo 3D">
</div>

| camada | papel |
| --- | --- |
| `servidor.py` | HTTP só em loopback, sessão e token, API `/api/*`, eventos por SSE |
| `gemini.py` · `voz.py` | Gemini Live por WebSocket: PCM do microfone entra, áudio e chamadas de função saem |
| `cerebro.py` · `agentes.py` | o modelo escolhe ferramentas tipadas; o servidor valida antes de executar |
| `acoes.py` · `tela.py` · `maos.py` | abrir app ou site, ler RAM e disco, capturar a tela, mover mouse e teclado |
| `memoria.py` · `grafo.py` | fatos viram grafo: projetos, preferências, rotinas, lições |
| `briefing/` | "bom dia" ou duas palmas: panorama, clima, e-mails, WhatsApp, g1 e saúde em paralelo |
| `outras_extensoes.py` · `outras-mcp/motor.mjs` | catálogo de 175 extensões MCP, com conexão remota, stdio e login pelo navegador |
| `buraco.js` · `app-desktop/` | núcleo buraco negro 3D em WebGL, Electron em Wayland/niri, launcher nativo e serviços de usuário do systemd |

**fluxo:** microfone → PCM → Gemini Live → ferramenta tipada validada pelo servidor → resultado no SSE → HUD e memória.

<div align="center">
<sub>hands cook · nada discute · o rail continua</sub>
</div>
