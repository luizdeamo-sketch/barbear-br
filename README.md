# barbear-br

Redirecionamento do domínio **somosbarbear.com.br** para o site oficial **https://somosbarbear.com**.

Este repositório não tem conteúdo próprio: é só uma página que leva quem entra pelo `.com.br`
para o `.com` (o site de verdade, servido pelo repositório `barbear-demo`).

- `CNAME` fixa o domínio próprio deste GitHub Pages: `somosbarbear.com.br`.
- `index.html` e `404.html` fazem o redirecionamento (meta refresh + JS).
- O DNS do `.com.br` (no Registro.br) aponta para o GitHub Pages; o GitHub emite o HTTPS.
