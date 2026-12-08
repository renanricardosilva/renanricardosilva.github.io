# Portfólio de Renan Ricardo Silva

Site pessoal com meus projetos de dados ambientais, feito com [Quarto](https://quarto.org) e publicado no GitHub Pages.

## Estrutura

```
_quarto.yml              configuração do site (menu, rodapé, tema)
index.qmd                página inicial
gestao-publica.qmd       entregas na SEAMA
sobre.qmd                trajetória e formação
projetos/                um estudo de caso por projeto
assets/tema.scss         cores e tipografia
assets/                  imagens, favicon e imagem de prévia (og.png)
.github/workflows/       publicação automática no GitHub Pages
```

## Rodar localmente

```bash
quarto preview
```

## Publicar

A cada `git push` na branch `main`, o GitHub Actions renderiza o site e publica na branch `gh-pages`.
Na primeira vez, rode `quarto publish gh-pages` localmente para criar a branch e, no GitHub,
em Settings > Pages, escolha a branch `gh-pages` como fonte.

## Modelo de estudo de caso

Cada página em `projetos/` segue o mesmo roteiro: o problema, os dados, a arquitetura,
as decisões, o resultado e os próximos passos.
