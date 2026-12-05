# Next-landingpage

Landing page em React/Next.js, projeto do curso Front Academy para praticar conceitos de React, Next.js, Sass e mixins. A página inicial é composta por um cabeçalho (Header) e uma seção de boas-vindas (Welcome), com estilos em SCSS Modules e variáveis de cor centralizadas em mixins.

Layout de referência: [Adobe XD](https://xd.adobe.com/view/2378ec0e-7bad-4788-9b0b-f43507085560-762b/specs/)

## Stack

- Next.js 15.1.4 (Pages Router)
- React 19
- Sass (SCSS Modules)

## Estrutura

```
src/
  pages/
    index.jsx         # Home — renderiza Header + Welcome
    _app.jsx          # App customizado
    Home.module.scss
    api/              # API routes do Next.js
  components/
    Header/           # Cabeçalho da landing page
    Welcome/          # Seção de boas-vindas
    Button/           # Botão reutilizável
  styles/
    globals.scss
    mixins/
      colors.sass     # Variáveis de cor
```

## Como rodar

Pré-requisitos: Node.js 20+ e npm.

```bash
npm install
npm run dev
```

Abra http://localhost:3000 no navegador.

Outros comandos:

```bash
npm run build   # build de produção
npm run start   # serve o build de produção
npm run lint    # lint
```

## Status

Projeto de estudo: página inicial com Header e Welcome, estilização com Sass/mixins e estrutura de componentes pronta para novas seções. Próximo passo possível: publicar um deploy (Vercel) e adicionar o link aqui.

## Licença

MIT — veja [LICENSE](LICENSE).
