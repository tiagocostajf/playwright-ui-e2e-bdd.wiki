# 🏗️ Arquitetura do Projeto

## Estrutura de Pastas

```
playwright-ui-e2e-bdd/
├── playwright/
│   ├── .auth/                    # Storage state de autenticação
│   ├── e2e/                      # Testes E2E
│   │   ├── regression/           # Testes de regressão
│   │   │   ├── register-validation.spec.ts
│   │   │   ├── search-products-logged-in.spec.ts
│   │   │   └── search-products.spec.ts
│   │   └── smoke/                # Testes de fumaça (fluxos principais)
│   │       ├── contact-us.logged-in.spec.ts
│   │       ├── contact-us.spec.ts
│   │       ├── products.logged-in.spec.ts
│   │       ├── products.spec.ts
│   │       ├── register.spec.ts
│   │       ├── test-cases.logged-in.spec.ts
│   │       └── test-cases.spec.ts
│   ├── fixtures/                 # Fixtures customizadas do Playwright
│   │   └── pages.fixture.ts
│   ├── pages/                    # Page Objects
│   │   ├── BasePage.ts
│   │   ├── ContactUsPage.ts
│   │   ├── ProductsPage.ts
│   │   ├── RegisterPage.ts
│   │   └── TestCasesPage.ts
│   ├── support/                  # Setup e configurações de suporte
│   │   └── auth.setup.ts
│   └── utils/                    # Utilitários
│       ├── auth-state.ts
│       ├── test-case-ids.ts
│       └── test-data.ts
├── playwright-report/            # Relatórios HTML gerados
├── test-results/                 # Resultados dos testes
├── playwright.config.ts          # Configuração do Playwright
├── package.json
└── tsconfig.json
```

## Padrões de Design

### Page Object Model (POM)

Cada página do site é representada por uma classe dentro de `playwright/pages/`.

- **`BasePage.ts`** → Classe base com métodos e seletores comuns a todas as páginas
- **`RegisterPage.ts`** → Page Object da página de registro
- **`ContactUsPage.ts`** → Page Object da página de contato
- **`ProductsPage.ts`** → Page Object da página de produtos
- **`TestCasesPage.ts`** → Page Object da página de casos de teste

### Fixtures

O arquivo `playwright/fixtures/pages.fixture.ts` estende o `test` do Playwright para injetar os Page Objects automaticamente nos testes, evitando instanciação manual.

### Autenticação

- **`playwright/support/auth.setup.ts`** → Setup project que realiza login e salva o estado de autenticação em `playwright/.auth/`
- **`playwright/utils/auth-state.ts`** → Utilitário para gerenciar o estado da autenticação
- Testes com sufixo `.logged-in.spec.ts` utilizam o storage state salvo para executar como usuário autenticado

### Organização dos Testes

Os testes são divididos em duas camadas:

| Camada | Pasta | Finalidade |
|---|---|---|
| **Smoke** | `e2e/smoke/` | Fluxos principais e críticos do sistema |
| **Regression** | `e2e/regression/` | Validações detalhadas, cenários alternativos e edge cases |

### Convenção de Nomenclatura de Arquivos

| Padrão | Significado |
|---|---|
| `*.spec.ts` | Teste executado sem autenticação (usuário deslogado) |
| `*.logged-in.spec.ts` | Teste executado com usuário autenticado |

## Fluxo de Execução

```
playwright.config.ts (configuração + projects)
       ↓
auth.setup.ts (login e salva storage state)
       ↓
Fixture (pages.fixture.ts - injeta Page Objects)
       ↓
Spec Files (e2e/smoke/ ou e2e/regression/)
       ↓
Page Objects (pages/*.ts)
       ↓
Playwright API → Browser
```