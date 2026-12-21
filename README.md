# Android Dev BR (`androiddevbr.org`)

Site oficial da comunidade [Android Dev BR](https://androiddevbr.org/), construído com [Hugo](https://gohugo.io/) e publicado automaticamente no GitHub Pages.

## Desenvolvimento local

Requer [Hugo Extended](https://gohugo.io/installation/) (`v0.172+`):

```bash
hugo server
```

Build de produção:

```bash
hugo --gc --minify
```

## Estrutura do projeto

- [`hugo.toml`](hugo.toml): configuração principal, URLs da comunidade (`discord`, `github`, `codeOfConduct`) e formatos de saída (`HTML`, `llms.txt`).
- [`data/initiatives.yaml`](data/initiatives.yaml): lista de iniciativas exibidas na página inicial (Discord, YouTube, Medium, Material de Estudo, GitHub, Mural de Vagas, Podcast, Newsletter e Slack).
- [`layouts/`](layouts/): templates HTML (`baseof.html`, `home.html`, `brand.html`, `404.html`, `robots.txt`, `home.llms.txt`).
- [`assets/css/style.css`](assets/css/style.css): estilos completos (tema claro/escuro e layout responsivo mobile-first).
- [`content/marca.md`](content/marca.md): página de identidade visual (`/marca/`).
- [`static/`](static/): fontes self-hosted (`Space Grotesk` e `DM Sans`), favicons, logo oficial, foto da comunidade e [`CNAME`](static/CNAME).
- [`socials/`](socials/README.md): kit de artes para redes sociais (Discord, YouTube, LinkedIn, Twitter/Bluesky/Mastodon e Open Graph — mantido fora do build público do Hugo).
- [`.github/workflows/github-pages.yml`](.github/workflows/github-pages.yml): workflow de build e deploy automático no GitHub Pages ao fazer push na branch `main`.

## Como contribuir

1. Para adicionar, editar ou arquivar uma iniciativa, altere [`data/initiatives.yaml`](data/initiatives.yaml) e abra um Pull Request.
2. Siga o [Código de Conduta](https://github.com/androiddevbr/codigo-de-conduta) da comunidade.

## Licença

Código aberto sob a [Licença MIT](LICENSE).
