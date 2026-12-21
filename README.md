# Graciosa Ovelha

> Um caminho diário pela Torah à luz da Cabalá autêntica.

Versão 1 da estrutura do site **Graciosa Ovelha**, construída com Astro + Starlight e preparada para publicação automática no GitHub Pages.

## O que já está pronto

- tema escuro minimalista em preto, marrom e dourado;
- modo claro/escuro nativo do Starlight;
- pesquisa full-text com Pagefind;
- índice automático dos títulos de cada página;
- navegação anterior/próximo;
- links permanentes para títulos;
- layout responsivo;
- metadados próprios para data, categoria, livro, capítulo e parashat;
- cinco livros da Torah estruturados;
- 187 capítulos pré-criados como rascunhos;
- 54 parashot pré-criadas como rascunhos;
- seção de Estudos, Glossário e Sobre;
- publicação automática via GitHub Actions.

## Requisitos locais

- Node.js 22.12 ou superior. Recomenda-se Node.js 24 LTS/estável.
- npm.

```bash
npm install
npm run dev 
```

> O servidor local indicará o endereço de acesso, normalmente `http://localhost:4321/`.

Para conferir a versão de produção:

```bash
npm run build
npm run preview
```

## Primeiro envio ao GitHub

Esta V1 pressupõe:

- usuário/organização do GitHub: `graciosaovelha`;
- repositório: `graciosaovelha`;
- URL final: `https://graciosaovelha.github.io`.

Se algum desses nomes for diferente, altere as constantes `SITE`, `BASE` e `REPOSITORY` em `astro.config.mjs` antes de publicar.

Depois de colocar os arquivos no repositório:

1. Abra **Settings → Pages** no GitHub.
2. Em **Build and deployment → Source**, selecione **GitHub Actions**.
3. Faça um commit/push para a branch `main`.
4. O workflow `.github/workflows/deploy.yml` fará o build e o deploy.

O primeiro `npm install` local criará `package-lock.json`. É recomendável versioná-lo no repositório depois disso para builds ainda mais reproduzíveis.

## Como publicar um estudo diário

Os arquivos já existem em, por exemplo:

```text
src/content/docs/torah/bereshit/capitulo-01.md
```

Para publicar:

1. Abra o arquivo desejado.
2. Escreva o estudo.
3. Troque `draft: true` por `draft: false` ou remova a linha `draft`.
4. Acrescente a data, se desejar:

```yaml
publishedAt: 2026-08-28
```

5. Faça commit.

## Como publicar uma parashat

O processo é igual. Exemplo:

```text
src/content/docs/parashot/bereshit/noach.md
```

Edite o conteúdo, altere `draft: true` para `draft: false`, informe `publishedAt` e faça commit.

## Estrutura

Consulte `ARVORE_DO_PROJETO.txt` para a árvore completa de diretórios e arquivos gerados.

## Identidade visual

A V1 inclui um **logo SVG provisório**, pequeno e vetorial, para que o site funcione imediatamente sem depender de imagens externas. Ele pode ser substituído depois sem alterar a arquitetura do projeto.

Os arquivos principais da identidade visual são:

```text
src/assets/logo.svg
public/favicon.svg
src/styles/custom.css
```

## Idiomas

A língua raiz está configurada como `pt-BR`. A estrutura do Starlight permite adicionar outros idiomas posteriormente sem reconstruir o projeto do zero.

<!--
Prepare a parashá desta semana no padrão Graciosa Ovelha. Se já tiver uma versão dela no nosso acervo original do WordPress, recupe o conteúdo de lá, senão crie do zero.
-->

<!--
@I Prepare Bereshit X no padrão Graciosa Ovelha.
@I Prepare Shemot X no padrão Graciosa Ovelha.
@I Prepare Vayikra X no padrão Graciosa Ovelha.
@I Prepare Bamidbar X no padrão Graciosa Ovelha.
@I Prepare Devarim X no padrão Graciosa Ovelha.
-->

<!--
Corrija o texto abaixo referente à introdução de XXXXXX 12. Primeiro, apenas o item 'Introdução' é principal (#), os outros devem ser ###, #### ..., não usamos ## nessa etapa. Também notei que há muitos erros de concordância que estão atrapalhando o entendimento do texto, melhore isso! Também há um uso excessivo de pontos continuativos dentro de um único parágrafo, ajuste para incluir mais vírgulas do que pontos, de uma forma que fique coerente gramaticamente.

Segue a baixo/em anexo o texto a ser corrigido:
-->

<!--
draft: false
status: em-andamento
status: em-revisao
status: concluido
-->

<!--
sidebar:
  order: 85
---

<a href="https://drive.google.com/file/d/1uXrEP-7VljQtBanHvWOjnUbOZMUThJAg/view?usp=sharing" target="_blank" rel="noopener noreferrer">🎧 Ouvir áudio</a> | <a href="https://drive.google.com/uc?export=download&id=1uXrEP-7VljQtBanHvWOjnUbOZMUThJAg" target="_blank" rel="noopener noreferrer">⬇️ Baixar áudio</a>

---

**Nitzavim–Vayeilech** abrange:

> **Nitzavim:** Devarim/Deuteronômio 29:9–30:20  
> **Vayeilech:** Devarim/Deuteronômio 31:1–30

- <a href="/torah/devarim/capitulo-29/" target="_blank" rel="noopener noreferrer">Devarim — Capítulo 29</a>  
- <a href="/torah/devarim/capitulo-30/" target="_blank" rel="noopener noreferrer">Devarim — Capítulo 30</a>  
- <a href="/torah/devarim/capitulo-31/" target="_blank" rel="noopener noreferrer">Devarim — Capítulo 31</a>  
-->

<!--
Coloque o texto a baixo, sem a formatação markdown, em uma caixa de seleção para eu só copiar e colar:
-->
