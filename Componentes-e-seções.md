# Componentes e seções

O portfólio foi dividido em seções implementadas como componentes Angular em `src/app/components/`.

## Componente raiz
- `src/app/app.component.ts`
  - Responsável por compor as seções do site (ex.: incluir `<app-hero>`, `<app-about>`, etc.)
  - Normalmente concentra estrutura/ordem do layout

## Navegação
- `src/app/components/nav/nav.component.ts`
  - Responsável por navegação entre seções
  - Se estiver usando âncoras (`#about`, `#contact`), mantenha consistência entre:
    - ids no HTML das seções
    - links no nav
    - seletores/asserções dos testes Cypress

## Seções
### Hero
- `src/app/components/hero/hero.component.ts`
Conteúdo típico:
- Nome + headline
- Links principais (GitHub/LinkedIn)
- CTA para projetos/contato

### About
- `src/app/components/about/about.component.ts`
Conteúdo típico:
- Resumo profissional
- Foco em impacto/objetivo

### Stack
- `src/app/components/stack/stack.component.ts`
Conteúdo típico:
- Tecnologias por categoria (frontend, testes, tooling)

### Certs
- `src/app/components/certs/certs.component.ts`
Conteúdo típico:
- Lista de certificados
- Links para validação quando houver

### Roadmap
- `src/app/components/roadmap/roadmap.component.ts`
Conteúdo típico:
- Próximos estudos/temas
- Itens planejados (curto/médio prazo)

### Contact
- `src/app/components/contact/contact.component.ts`
Conteúdo típico:
- Email / LinkedIn / GitHub
- (Opcional) formulário

## Boas práticas para manutenção
- Prefira deixar textos/links “de conteúdo” concentrados no componente correspondente (para evitar procurar em vários lugares).
- Quando mudar a ordem/ids das seções:
  1) atualize o `nav`
  2) revise os testes E2E (Cypress)