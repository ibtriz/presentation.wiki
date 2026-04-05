# Testes (Cypress)

Este projeto usa **Cypress** para testes E2E do portfólio.

## Dependências
No `package.json`:
- `cypress`
- `start-server-and-test` (para subir o app e rodar os testes automaticamente)

## Comandos (scripts do projeto)
Conforme `package.json`:

- Abrir UI do Cypress:
  - `npm run cy:open`

- Rodar Cypress em modo headless:
  - `npm run cy:run`

- Rodar E2E com app iniciado automaticamente:
  - `npm run test:e2e`

O script `test:e2e` faz:
1) `start` (que roda `ng serve`)
2) espera `http://localhost:4200` responder
3) executa `cy:run`

## Estrutura
- Suporte do Cypress:
  - `cypress/support/e2e.ts`

- Specs:
  - geralmente em `cypress/e2e/*.cy.ts` (padrão Cypress 10+)