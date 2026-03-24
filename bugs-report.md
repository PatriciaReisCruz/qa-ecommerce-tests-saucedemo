# Test Report - Sauce Demo

## TEST-001: Validação de campos obrigatórios no login

Descrição:
Verificar comportamento do sistema ao tentar login sem preencher os campos.

Passos:
1. Acessar o site
2. Clicar em Login sem preencher dados

Resultado esperado:
- Sistema deve impedir login e exibir mensagem de erro

Resultado atual:
- Sistema exibiu mensagem: "Epic sadface: Username is required"

Conclusão:
- Comportamento correto, sistema validando campos obrigatórios
