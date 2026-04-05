# Wiki — ibtriz/presentation (Portfolio)

Este repositório é um portfólio/apresentação pessoal feito em **Angular** (TypeScript) com **SCSS** e **testes E2E com Cypress**.

## Visão geral
O site é composto por seções implementadas como componentes em `src/app/components/` e orquestradas pelo `AppComponent`.

### Seções/componentes principais
- **Hero** — `src/app/components/hero/hero.component.ts`
- **Nav** — `src/app/components/nav/nav.component.ts`
- **About** — `src/app/components/about/about.component.ts`
- **Stack** — `src/app/components/stack/stack.component.ts`
- **Certs** — `src/app/components/certs/certs.component.ts`
- **Roadmap** — `src/app/components/roadmap/roadmap.component.ts`
- **Contact** — `src/app/components/contact/contact.component.ts`

## Onde mexer (guia rápido)
- Estrutura geral do app: `src/app/app.component.ts`
- HTML base: `src/index.html`
- Bootstrap do Angular: `src/main.ts`
- Estilos globais: `src/styles.scss`

## Build gerado
O conteúdo gerado pelo build está em `dist/portfolio/browser/` (HTML/CSS/JS empacotados).

> Observação: a pasta `dist/` normalmente é artefato de build. Se você mantiver no repositório, esta Wiki serve como referência do que é “código fonte” (`src/`) e o que é “saída compilada” (`dist/`).

## Testes
Os testes E2E foram implementados com **Cypress**.
Veja detalhes em: **[[Testes (Cypress)]]**.

## Páginas desta Wiki
- [[Estrutura do projeto]]
- [[Componentes e seções]]
- [[Estilos (SCSS)]]
- [[Testes (Cypress)]]
- [[FAQ]]