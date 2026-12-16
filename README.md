# Altostratus

Site institucional de www.altostratus.com.br: automação com IA para a operação de empresas
(atendimento no WhatsApp, funil de vendas, cobranças, agentes internos), com o caso real da academia.

## Estrutura

`site/` é um site estático, sem build: `index.html`, `styles.css`, `favicon.svg`, `robots.txt`, `sitemap.xml`.

## Ver localmente

    cd site && python3 -m http.server 8080

## Publicar

Copiar o conteúdo de `site/` para a pasta servida pelo servidor web da VPS, no lugar do build React atual.
Guarde um backup da pasta atual antes de trocar.
