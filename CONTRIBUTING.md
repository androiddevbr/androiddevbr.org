# Contribuindo com o site da Android Dev BR

Obrigado por ajudar a manter o site oficial da [Android Dev BR](https://androiddevbr.org/) atualizado.

## Requisitos

- [Hugo Extended](https://gohugo.io/installation/) (`v0.172+`)
- Git

## Rodando localmente

```bash
git clone https://github.com/androiddevbr/androiddevbr.org.git
cd androiddevbr.org
hugo server
```

O site ficará disponível em `http://localhost:1313/`.

Antes de abrir um Pull Request, valide o build de produção:

```bash
hugo --gc --minify
```

## Editando iniciativas

As iniciativas exibidas na página inicial ficam em [`data/initiatives.yaml`](data/initiatives.yaml).

Cada item aceita os campos:

- `title`: nome da iniciativa
- `icon`: `discord`, `video`, `article`, `briefcase`, `book`, `github`, `mic`, `mail` ou `slack`
- `description`: descrição curta em português (`pt-BR`)
- `url` e `cta`: link de destino e texto do botão (opcional quando `coming_soon: true`)
- `badge`: selo opcional (ex.: `"Principal"`, `"Em breve"`, `"Descontinuado"`)
- `featured`, `coming_soon` ou `discontinued`: destaca ou marca o estado do card

## Abrindo um Pull Request

1. Crie uma branch descritiva a partir da `main`.
2. Mantenha as alterações pequenas, diretas e testadas localmente com `hugo --gc --minify`.
3. Se alterar visual ou layout, inclua prints (desktop e mobile, tema claro e escuro) na descrição do PR.
4. Todo o conteúdo público do site deve estar em português (`pt-BR`).

## Código de Conduta

Todas as interações neste repositório seguem o [Código de Conduta da Android Dev BR](https://github.com/androiddevbr/codigo-de-conduta).
