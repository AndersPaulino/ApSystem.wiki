## Welcome to the ApStock wiki!

## Dia 11-05-2023 15:23

### Ao realizar testes dos métodos GET, PUT e POST das classes FornecedorController e FornecedorService, foi identificado um erro no método validarFornecedor da classe FornecedorService. Este método está realizando corretamente a validação dos campos nomeFornecedor, telefoneFornecedor e email. No entanto, ao utilizar o mesmo método de validação para atualizar um Fornecedor já cadastrado, verificou-se que não é possível atualizar os campos individualmente. Portanto, é necessário criar um outro método de validação específico para o método de atualização.

