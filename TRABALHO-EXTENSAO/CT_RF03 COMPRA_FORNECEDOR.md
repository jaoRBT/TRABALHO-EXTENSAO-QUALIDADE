### Caso de Teste 01: Compra concluída com sucesso

| ID | Descrição |
| :--- | :--- |
| C03-CT01 | Compra lançada, estoque atualizado e caixa alimentado. |

| **Pré-condições** |
| :--- |
| - Fornecedor e Produtos devidamente cadastrados. |

| **Passos** |
| :--- |
| DADO que inicio uma nova compra e adiciono os produtos. QUANDO finalizo o processo. ENTÃO a compra deve ser processada e o estoque alimentado. |

| **Critérios de Aceitação** |
| :--- |
| - Status da compra definido como CONFIRMADA. |
| - Teste evidenciado e aprovado. |
| https://jam.dev/c/2d4a5562-0058-4ae8-b7c1-ab905dfd7292 |

---

### Caso de Teste 02: Fornecedor cadastrado com sucesso

| ID | Descrição |
| :--- | :--- |
| C03-CT02 | Cadastro de novo fornecedor e redirecionamento para a listagem. |

| **Pré-condições** |
| :--- |
| - Nenhuma. |

| **Passos** |
| :--- |
| DADO que acesso a tela de cadastro de fornecedores e preencho os dados obrigatórios. QUANDO clico em **Salvar**. ENTÃO o sistema deve registrar o novo fornecedor com sucesso. |

| **Critérios de Aceitação** |
| :--- |
| - Teste evidenciado e **reprovado**: O sistema apresentou erro na validação do campo CEP, mesmo com um dado válido inserido. |
| https://jam.dev/c/7367e25b-0d97-464d-a34b-ce5904dfdfc2 |

---

### Caso de Teste 03: Fornecedor não informado

| ID | Descrição |
| :--- | :--- |
| C03-CT03 | Sistema deve impedir criação de compra sem fornecedor vinculado. |

| **Pré-condições** |
| :--- |
| - Nenhuma. |

| **Passos** |
| :--- |
| DADO que tento criar uma compra sem selecionar um fornecedor. QUANDO clico em **Salvar**. ENTÃO o sistema deve bloquear a ação. |

| **Critérios de Aceitação** |
| :--- |
| - Exibição da mensagem de alerta “Fornecedor obrigatório”. |
| - Teste evidenciado e aprovado. |
| https://jam.dev/c/ca838968-6c7b-4cc2-9788-c6a93c20b352 |