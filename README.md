# Numerologia e Luz

Site e dashboard estáticos em português (PT), espanhol (ES) e inglês (EN), com navegação entre `index.html` e `site/index.html` e idioma persistido no navegador.

## Recursos

- Dashboard Bento em `index.html`, com atalhos para a calculadora, contato, voucher e opções de cartas — sem preços.
- Site completo em `site/index.html`, com navegação interna por âncoras e detalhes das cartas numerológicas.
- A seção de voucher apresenta a opção de presente e encaminha a solicitação pelo WhatsApp; não há fluxo automático de resgate.
- Imagens da marca em `assets/`, como `assets/anahi.jpg` e `assets/voucher.jpg`.

A branch `feat/dash-bento` já está alinhada com `main`. Revise as alterações antes de qualquer merge futuro.

## Rodar localmente

Não há dependências nem etapa de build. Na raiz do projeto, rode:

```bash
python3 -m http.server 8080
```

Abra <http://localhost:8080>. O site completo também pode ser acessado em <http://localhost:8080/site/>.

## Publicação

O projeto pode ser publicado na Cloudflare Pages usando a raiz do repositório como diretório de saída e sem comando de build. Não versione chaves, tokens, credenciais ou dados pessoais.
