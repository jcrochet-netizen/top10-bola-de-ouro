# Top 10 — Bola de Ouro (pt-BR)

Widget interativo **drag & drop** (versão em português do Brasil): arraste 14 candidatos
para montar seu Top 10 da Bola de Ouro. Mouse **e** toque. Cada jogador mostra o **clube**
e a **bandeira** da nacionalidade.

## Dados e fotos

- **Fotos dos jogadores**: API **Sportmonks** (CDN público, CORS ativado → a imagem
  compartilhável funciona sem hospedar os arquivos). A chave da API não é exposta.

## Funcionalidades

- Drag & drop unificado mouse / toque (coluna de candidatos **paginada** — setas + pontos)
- Botão **Validar** → tela de **recap** com o **Top 10 da comunidade** (por pontos, badge ao vivo)
- Compartilhar **X / Facebook / WhatsApp**
- **Download de uma imagem PNG** do ranking (canvas) + **compartilhamento nativo** no celular
- Tema claro, acento dourado, responsivo mobile (2 colunas), altura automática em iframe
  (`postMessage` → `{type:'top10bdor-height'}`), `noindex,nofollow`

## Voto da comunidade (Google Sheet)

Ao validar (10 jogadores), o voto é enviado a um **Google Apps Script** ligado a uma
**Google Sheet** dedicada; a tela de recap mostra o **ranking por pontos** (1º = 10 pts …
10º = 1 pt). Preencha `const VOTES_URL = "…"` com a URL `/exec` do deploy (Web App,
executar como Você, acesso: Qualquer pessoa). Enquanto vazio, o recap roda em modo local.

## Integração WordPress (bloco HTML personalizado)

```html
<h2>Monte seu Top 10 da Bola de Ouro</h2>
<p>De Kylian Mbappé a Lamine Yamal, passando por Ousmane Dembélé e Vitinha, classifique
os 14 candidatos e compartilhe seu Top 10 da Bola de Ouro.</p>

<iframe
  id="top10-bdo-br"
  src="https://jcrochet-netizen.github.io/top10-bola-de-ouro/"
  title="Monte seu Top 10 da Bola de Ouro"
  loading="lazy"
  scrolling="no"
  referrerpolicy="strict-origin-when-cross-origin"
  style="width:100%;max-width:660px;display:block;margin:0 auto;border:0;overflow:hidden;min-height:1000px;"></iframe>

<script>
(function () {
  var ORIGIN = 'https://jcrochet-netizen.github.io';
  var frame  = document.getElementById('top10-bdo-br');
  window.addEventListener('message', function (e) {
    if (e.origin !== ORIGIN) return;
    var d = e.data;
    if (!d || d.type !== 'top10bdor-height') return;
    var h = parseInt(d.height, 10);
    if (!h || h < 1) return;
    if (!frame) frame = document.getElementById('top10-bdo-br');
    if (frame) frame.style.height = h + 'px';
  }, false);
})();
</script>
```
