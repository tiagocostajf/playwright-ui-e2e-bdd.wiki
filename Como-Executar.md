# 🚀 Como Executar

## Pré-requisitos

- Node.js >= 18
- npm

## Instalação

```bash
git clone https://github.com/tiagocostajf/playwright-ui-e2e-bdd.git
cd playwright-ui-e2e-bdd
npm install
npx playwright install
```

## Executar Testes

```bash
# Todos os testes
npx playwright test

# Apenas testes smoke
npx playwright test playwright/e2e/smoke/

# Apenas testes de regressão
npx playwright test playwright/e2e/regression/

# Teste específico
npx playwright test playwright/e2e/smoke/register.spec.ts

# Modo headed (visualizar o browser)
npx playwright test --headed

# Modo UI (interface interativa)
npx playwright test --ui

# Modo debug
npx playwright test --debug
```

## Relatórios

```bash
# Gerar e abrir relatório HTML
npx playwright show-report
```

O relatório é salvo na pasta `playwright-report/`.

## Executar por grep (tag/nome)

```bash
# Executar testes que contenham "register" no nome
npx playwright test --grep "register"

# Executar testes que contenham "contact" no nome
npx playwright test --grep "contact"
```