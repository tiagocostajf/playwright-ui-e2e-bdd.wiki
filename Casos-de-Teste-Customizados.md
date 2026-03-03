# 🧪 Casos de Teste Customizados

Casos de teste adicionais identificados durante a análise do site [Automation Exercise](https://automationexercise.com/) que complementam os cenários originais.

---

## 🔐 Autenticação & Registro

### TC-C01: Registro com campos obrigatórios vazios
**Prioridade:** Alta  
**Descrição:** Verificar que o formulário de registro exibe mensagens de validação ao submeter sem preencher campos obrigatórios.

**Passos:**
1. Navegar para a página de Signup
2. Clicar em "Signup" sem preencher os campos
3. Verificar que mensagens de erro são exibidas

---

### TC-C02: Registro com email em formato inválido
**Prioridade:** Alta  
**Descrição:** Verificar validação de formato de email no registro.

**Passos:**
1. Navegar para a página de Signup
2. Inserir nome válido
3. Inserir email inválido (ex: "teste", "teste@", "@teste.com")
4. Clicar em "Signup"
5. Verificar mensagem de erro de formato

---

### TC-C03: Login com campos vazios
**Prioridade:** Média  
**Descrição:** Verificar comportamento ao tentar login sem preencher credenciais.

---

## 🛒 Carrinho & Checkout

### TC-C04: Adicionar mesmo produto múltiplas vezes ao carrinho
**Prioridade:** Alta  
**Descrição:** Verificar que a quantidade é incrementada corretamente ao adicionar o mesmo produto.

---

### TC-C05: Atualizar quantidade de produto no carrinho
**Prioridade:** Alta  
**Descrição:** Verificar que o total é recalculado ao alterar a quantidade.

---

### TC-C06: Carrinho vazio - Verificar mensagem
**Prioridade:** Média  
**Descrição:** Verificar que uma mensagem adequada é exibida quando o carrinho está vazio.

---

### TC-C07: Checkout sem estar logado
**Prioridade:** Alta  
**Descrição:** Verificar que o usuário é redirecionado para login ao tentar fazer checkout sem autenticação.

---

## 🔍 Busca & Navegação

### TC-C08: Busca com string vazia
**Prioridade:** Baixa  
**Descrição:** Verificar comportamento ao buscar sem digitar nada.

---

### TC-C09: Busca com caracteres especiais
**Prioridade:** Média  
**Descrição:** Verificar que a busca não quebra com caracteres como `<script>`, `' OR 1=1`, etc.

---

### TC-C10: Navegação pelo menu de categorias
**Prioridade:** Média  
**Descrição:** Verificar que todas as categorias do menu lateral são acessíveis e exibem produtos corretos.

---

## 📱 UI & UX

### TC-C11: Verificar responsividade da página
**Prioridade:** Baixa  
**Descrição:** Verificar layout em diferentes resoluções (desktop, tablet, mobile).

---

### TC-C12: Verificar carregamento de imagens dos produtos
**Prioridade:** Baixa  
**Descrição:** Verificar que todas as imagens de produtos carregam corretamente (sem broken images).

---

### TC-C13: Verificar links do footer
**Prioridade:** Baixa  
**Descrição:** Verificar que todos os links no footer redirecionam para as páginas corretas.

---

## 📊 Status de Implementação

| # | Caso de Teste | Prioridade | Status |
|---|---|---|---|
| TC-C01 | Registro com campos vazios | Alta | ⬜ Pendente |
| TC-C02 | Registro com email inválido | Alta | ⬜ Pendente |
| TC-C03 | Login com campos vazios | Média | ⬜ Pendente |
| TC-C04 | Mesmo produto múltiplas vezes | Alta | ⬜ Pendente |
| TC-C05 | Atualizar quantidade no carrinho | Alta | ⬜ Pendente |
| TC-C06 | Carrinho vazio | Média | ⬜ Pendente |
| TC-C07 | Checkout sem login | Alta | ⬜ Pendente |
| TC-C08 | Busca com string vazia | Baixa | ⬜ Pendente |
| TC-C09 | Busca com caracteres especiais | Média | ⬜ Pendente |
| TC-C10 | Navegação por categorias | Média | ⬜ Pendente |
| TC-C11 | Responsividade | Baixa | ⬜ Pendente |
| TC-C12 | Carregamento de imagens | Baixa | ⬜ Pendente |
| TC-C13 | Links do footer | Baixa | ⬜ Pendente |