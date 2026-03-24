# Test Cases - Sauce Demo

## TC-001: Login válido
**Objetivo:** Validar login com credenciais corretas

Passos:
1. Acessar https://www.saucedemo.com
2. Inserir usuário: standard_user
3. Inserir senha: secret_sauce
4. Clicar em Login

Resultado esperado:
- Usuário deve acessar a página de produtos


------------------------------------------------------

## TC-002: Login inválido
**Objetivo:** Validar erro com dados incorretos

Passos:
1. Inserir usuário inválido
2. Inserir senha inválida
3. Clicar em Login

Resultado esperado:
- Sistema deve exibir mensagem de erro


-------------------------------------------------------

## TC-003: Adicionar produto ao carrinho
**Objetivo:** Validar adição ao carrinho

Passos:
1. Fazer login
2. Clicar em "Add to cart"

Resultado esperado:
- Produto aparece no carrinho


-------------------------------------------------------

## TC-004: Remover produto
**Objetivo:** Validar remoção do carrinho

Passos:
1. Adicionar produto
2. Remover produto

Resultado esperado:
- Produto removido


-------------------------------------------------------

## TC-005: Finalizar compra
**Objetivo:** Validar checkout

Passos:
1. Adicionar produto
2. Ir ao carrinho
3. Clicar em checkout
4. Preencher dados
5. Finalizar

Resultado esperado:
- Compra concluída com sucesso
