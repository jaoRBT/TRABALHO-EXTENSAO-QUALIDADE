### Caso de Teste 01: Cadastro de cliente PF com sucesso

| ID | Descrição |
| :--- | :--- |
| C04-CT01 | Cadastro básico deve ser salvo corretamente. |

| **Pré-condições** |
| :--- |
| - Nenhuma. |

| **Passos** |
| :--- |
| DADO que clico em “Novo” e preencho os campos obrigatórios. QUANDO clico em **Salvar**. ENTÃO o cliente deve ser registrado e aparecer na lista de cadastros. |

| **Critérios de Aceitação** |
| :--- |
| - Cadastro salvo com sucesso. |
| - Teste evidenciado e aprovado. |
| https://jam.dev/c/961de114-231f-4621-a0e0-e0d2fe7763c2 |

---

### Caso de Teste 02: Exclusão de Cliente cadastrado

| ID | Descrição |
| :--- | :--- |
| C04-CT03 | Sistema deleta registro e atualiza a tela de clientes. |

| **Pré-condições** |
| :--- |
| - Cliente previamente cadastrado no sistema. |

| **Passos** |
| :--- |
| DADO que acesso a tela de clientes e seleciono o registro desejado. QUANDO clico em **Excluir**. ENTÃO o sistema deve remover o cliente selecionado. |

| **Critérios de Aceitação** |
| :--- |
| - Exibição de alerta de confirmação/sucesso. |
| - Teste evidenciado e aprovado. |
| https://jam.dev/c/d4086dc1-ca94-4e48-ba54-9f237cf28056 |

---

### Caso de Teste 03: Habilitar limite para o cliente

| ID | Descrição |
| :--- | :--- |
| C04-CT03 | Validação de permissões financeiras nas configurações do cliente. |

| **Pré-condições** |
| :--- |
| - Cliente com cadastro ativo. |

| **Passos** |
| :--- |
| DADO que estou na tela de clientes, seleciono o usuário e clico no ícone de configurações. E habilito as opções **Dados Financeiros** e **Dependentes**. QUANDO clico em **Salvar**. ENTÃO o sistema deve solicitar as credenciais e a definição de um nome para confirmar a alteração. |

| **Critérios de Aceitação** |
| :--- |
| - Alterações salvas corretamente. |
| - Campos financeiros tornam-se visíveis. |
| - Teste evidenciado e aprovado. |
| https://jam.dev/c/d455c134-4a07-444b-87ed-1376c61512ff |