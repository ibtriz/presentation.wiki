# Estrutura do projeto

## Raiz
- `package.json` — scripts, dependências e tooling (Angular + Cypress)
- `package-lock.json` — lockfile
- `tsconfig.json` / `tsconfig.app.json` — configuração TypeScript/Angular
- `dist/portfolio/browser/` — saída do build (artefatos gerados)

## Código fonte (src/)
- `src/main.ts` — bootstrap da aplicação Angular
- `src/index.html` — documento HTML base
- `src/styles.scss` — estilos globais
- `src/app/app.component.ts` — componente raiz do app
- `src/app/components/*` — seções do portfólio como componentes

### Componentes
Dentro de `src/app/components/`:
- `hero/` — seção de abertura
- `nav/` — navegação/atalhos
- `about/` — sobre mim
- `stack/` — tecnologias/stack
- `certs/` — certificados
- `roadmap/` — próximos passos/estudos
- `contact/` — contato

## Testes (Cypress)
- `cypress/` — specs e suporte do Cypress
- `cypress/support/e2e.ts` — arquivo de suporte carregado pelos testes

> Os specs (arquivos `*.cy.ts`) ficam normalmente em `cypress/e2e/` (pela estrutura padrão do Cypress 10+).