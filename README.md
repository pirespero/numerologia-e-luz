# numerologia-e-luz

Site e dashboard multilíngue (**PT / ES / EN**) do projeto **Numerologia e Luz**.

A ideia é manter duas frentes que conversam entre si: um dashboard em estilo Bento (em desenvolvimento na branch `feat/dash-bento`) e o site completo com navegação interna por âncoras.

## O que tem aqui

- **Dashboard + site completo:** transição entre `index.html` e `site/index.html` mantendo o idioma escolhido pelo usuário (Português, Espanhol ou Inglês).
- **Seções principais:**
  - Detalhes de mapa/gráficos (no dashboard não exibimos preços, isso fica separado da visualização inicial).
  - Área de vouchers e resgate.
  - Contato direto.
- **Identidade visual:** imagens e assets da marca ficam em `/assets/` (como `/assets/anahi.jpg`).

## Como rodar localmente

Por ser um projeto estático em HTML/CSS/JS, dá para abrir com qualquer servidor local simples. Se tiver Python instalado:

```bash
python3 -m http.server 8080