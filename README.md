# ÉCLYR®

Site institucional do estúdio criativo ÉCLYR.

**Edição de vídeo · Criação de sites**

Site: [studioeclyr.com.br](https://studioeclyr.com.br)

## Estrutura

- `index.html`: página inicial, metadados de busca e dados estruturados.
- `servicos/`: páginas públicas de criação de sites e edição de vídeo.
- `antonio-augusto/`: perfil do fundador, também conhecido como Iceboy.
- `blog/`: página do blog e artigos com SEO e dados estruturados.
- `politica-de-privacidade/`: política de privacidade.
- `404.html`: página para endereços não encontrados.
- `assets/social-preview.png`: imagem compartilhada em redes sociais.
- `robots.txt` e `sitemap.xml`: orientação para mecanismos de busca.

## Publicar novos artigos

Cada artigo fica em `blog/<slug>/index.html`. Para adicionar um texto, inclua um card em `blog/index.html` e a URL em `sitemap.xml`, mantendo os metadados canônicos e o schema `BlogPosting`.

## Verificação do Google

A verificação existente do Google Search Console foi mantida no `index.html` e no arquivo `google8c104b96e201a3d6.html`. Preserve esses valores ao atualizar os metadados.

O site é estático em HTML, CSS e JavaScript e pode ser publicado na raiz do repositório.