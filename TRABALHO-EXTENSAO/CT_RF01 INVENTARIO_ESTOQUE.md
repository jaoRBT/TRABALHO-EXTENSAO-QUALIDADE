### Caso de Teste 01: Importar XML corretamente e gerar compra

| ID | Descrição |
| :--- | :--- |
| C01-CT01 | Importação de XML válido alimenta estoque corretamente. |

| **Pré-condições** |
| :--- |
| - XML válido disponível. |
| - Produtos da nota já existentes no cadastro. |

| **Passos** |
| :--- |
| DADO que acesso Pedidos > Importar XML de Compra, preencho CFOP, Grupo e ST Entrada e importo um XML válido. QUANDO clico em “Gerar Compra” e depois “Finalizar”. ENTÃO o estoque deve ser atualizado e a compra aparecer como “CONFIRMADA”. |

| **Critérios de aceitação** |
| :--- |
| - Compra confirmada. |
| - Produtos lançados no estoque. |
| - Teste realizado e evidenciado. |
| https://jam.dev/c/89307138-9921-4a90-9493-15c0f00adca1 |

---

### Caso de Teste 02: Falta de preenchimento obrigatório

| ID | Descrição |
| :--- | :--- |
| C01-CT03 | Bloqueio da importação sem CFOP ou Grupo. |

| **Pré-condições** |
| :--- |
| - Nenhuma. |

| **Passos** |
| :--- |
| DADO que estou na tela e deixo CFOP ou Grupo em branco. QUANDO tento importar XML. ENTÃO deve exibir mensagens de “campo obrigatório”. |

| **Critérios de aceitação** |
| :--- |
| - Campos obrigatórios validados. |
| - Testes realizados e evidenciados. |
| https://jam.dev/c/2d4a5562-0058-4ae8-b7c1-ab905dfd7292 |

---

### Caso de Teste 03: Gerar compra mas não confirmar entrada

| ID | Descrição |
| :--- | :--- |
| C01-CT04 | Compra deve permanecer pendente sem confirmação. |

| **Pré-condições** |
| :--- |
| - XML válido importado. |

| **Passos** |
| :--- |
| DADO que gero a compra. QUANDO saio da tela sem mudar o status para CONFIRMADA. ENTÃO a compra deve ficar com status “PENDENTE” e sem afetar o estoque. |

| **Critérios de aceitação** |
| :--- |
| - Estoque não alterado. |
| - Teste realizado e evidenciado. |
| https://jam.dev/c/b1514c36-8b4c-42ef-8cbf-8b20c6097ad3 |