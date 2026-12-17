# Northloop Apps — site

Site oficial da Northloop Apps, publicado em https://dnschuelter.github.io/
até eventual domínio próprio.

## Estrutura

- `index.html` — página principal com o catálogo de apps.
- `apps/<slug>.html` — página de cada app.
- `policy.html` — política de privacidade do Primeiro Currículo
  (URL já cadastrada no Google Play; não renomear).
- `support.html` — canal oficial de suporte.
- `app-ads.txt` — arquivo do AdMob; não alterar sem conferir o editor.
- `assets/` — logo e estilos da marca.

## Adicionar um novo app

1. Copiar um card em `index.html` e ajustar nome, descrição e links.
2. Criar `apps/<slug>.html` a partir de uma página existente.
3. Publicar a política do app e linkar no card e na ficha da loja.
4. Conferir `app-ads.txt` e o site cadastrado na ficha do app.

Contato oficial: northloopapps@gmail.com

## Multi-idioma (Lote 2 — preparado localmente em 2026-12-16, NÃO publicado)

- Raiz `/` — português pt-BR (conteúdo inalterado; só hreflang/canonical e
  seletor de idioma no cabeçalho).
- `/es/` — espanhol neutro es-419 (LATAM): hub, `apps/primer-curriculo.html`,
  `support.html`, `policy.html` (política traduzida fielmente da pt).
- `/pt-ao/` — português adaptado para África lusófona (AO/MZ/CV numa única
  pasta; vocabulário telemóvel/candidatura/formação académica): hub,
  `apps/primeiro-curriculo.html`, `support.html`, `policy.html`.
- Seletor PT | ES | PT-AO visível no cabeçalho de todas as páginas.
- hreflang em todas as páginas: pt-BR (raiz), es-419 (`/es/`),
  pt-AO/pt-MZ/pt-CV (`/pt-ao/`), x-default (raiz), URLs absolutas
  `https://dnschuelter.github.io/...`, com canonical própria por página.
- `app-ads.txt`: sem cópia nesta pasta (existe só no repo publicado
  `dnschuelter.github.io`); ao publicar, manter o da raiz intocável.
- Publicação: pendente de aprovação; esta pasta não é repo git.

## Indexação/SEO (preparado localmente em 2026-12-16, NÃO publicado)

- `robots.txt` — permite indexação e aponta o sitemap.
- `sitemap.xml` — 12 páginas (raiz, `/es/`, `/pt-ao/`) com alternates
  hreflang `xhtml:link` (pt-BR, es-419, pt-AO/MZ/CV, x-default).
- `llms.txt` — resumo factual do hub/app, links por idioma, contato e política.
- `404.html` — página não encontrada trilíngue, `noindex`.
- Todas as páginas: title/description únicos, canonical, hreflang, Open Graph,
  Twitter Card e JSON-LD (Organization nas homes; MobileApplication + FAQPage
  nas páginas do app, com FAQ visível; BreadcrumbList nas subpáginas).
- `app-ads.txt` continua sem cópia nesta pasta e intocável na publicação.
