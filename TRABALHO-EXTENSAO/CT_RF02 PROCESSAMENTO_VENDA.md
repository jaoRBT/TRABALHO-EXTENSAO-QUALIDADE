### Caso de Teste 01: Venda completa com sucesso

| ID | Descrição |
| :--- | :--- |
| C02-CT01 | Venda registrada, estoque reduzido e caixa alimentado. |

| **Pré-condições** |
| :--- |
| - Cliente, funcionário e produtos devidamente cadastrados. |
| - Produtos com saldo de estoque suficiente. |

| **Passos** |
| :--- |
| DADO que clico em **Novo** na tela de vendas, seleciono o cliente, o funcionário, a data e insiro os produtos. QUANDO finalizo e salvo a operação. ENTÃO a venda deve ser registrada e aparecer no Livro Caixa. |

| **Critérios de Aceitação** |
| :--- |
| - Estoque atualizado (baixa realizada). |
| - Caixa alimentado com o valor da venda. |
| - Teste realizado e evidenciado. |
| https://jam.dev/c/f6c968ce-3d9f-4646-8192-b54a685e5da3 |

---

### Caso de Teste 02: Finalizar venda sem selecionar tipo de documento

| ID | Descrição |
| :--- | :--- |
| C02-CT03 | Sistema deve impedir finalização sem informar o tipo de documento. |

| **Pré-condições** |
| :--- |
| - Venda preenchida e pronta para finalizar. |

| **Passos** |
| :--- |
| DADO que estou na tela de finalização da venda. QUANDO clico em “Salvar” sem selecionar o tipo de documento. ENTÃO o sistema deve exibir uma mensagem de erro impedindo a conclusão. |

| **Critérios de Aceitação** |
| :--- |
| - Finalização bloqueada pelo sistema. |
| - Teste evidenciado e aprovado. |
| https://jam.dev/c/03b1abf5-da30-46b7-ac21-2d18760f7992 |

---

### Caso de Teste 04: Cadastrar uma venda sem selecionar um cliente

| ID | Descrição |
| :--- | :--- |
| C02-CT04 | Sistema deve impedir cadastramento de venda sem cliente vinculado. |

| **Pré-condições** |
| :--- |
| - Campo cliente não preenchido. |

| **Passos** |
| :--- |
| DADO que estou na tela de vendas, clico em **Novo** e deixo o campo cliente vazio. QUANDO clico em **Salvar**. ENTÃO o sistema deve exibir um erro informando a obrigatoriedade de selecionar um cliente. |

| **Critérios de Aceitação** |
| :--- |
| - Cadastramento da venda bloqueado. |
| - Teste evidenciado e aprovado. |
| https://jam.dev/c/e473679a-cb0e-4c6f-86fc-feed9ee07462 |