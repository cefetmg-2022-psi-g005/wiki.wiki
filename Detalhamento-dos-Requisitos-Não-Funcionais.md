#  Detalhamento dos Requisitos Não-Funcionais

## Descrição das Classes de Domínio

|#| Nome | Descrição |
|:-:|:-|:-|
| 1 | Usuário | A classe representa um usuário geral do sistema, podendo ser uma Startup, Corporate ou Administrador. |
| 2 | Empresa | A classe representa uma Startup ou Corporate, contendo os atributos e métodos que são comuns a ambas. |
| 3 | Startup | A classe representa um usuário do tipo Startup no sistema. |
| 4 | Corporate | A classe representa um usuário do tipo Corporate no sistema. |
| 5 | Administrador | A classe representa um usuário do tipo Administrador, responsável por validar o cadastro de usuários do tipo Startup e Corporate. Possui os atributos e métodos próprios do administrador do sistema. |
| 6 | Contato | A classe representa as informações de contato de um usuário do sistema. |
| 7 | Serviço | A classe representa os serviços oferecidos por uma Startup e Corporate. |
| 8 | Arquivo | A classe representa os arquivos de um objeto Empresa. |
| 9 | Reunião | A classe representa os atributos e métodos de uma reunião entre dois objetos Empresa (Startup ou Corporate). |
| 10 | StatusEnc | A classe representa o status do objeto Reunião (pendente ou confirmado). |
| 11 | StatusUsu | A classe representa o status do objeto Empresa (pendente: caso o Administrador não tenha aceitado o cadastro do Usuário; ou ativo: caso o Administrador tenha aceitado o cadastro do Usuário e a Startup ou Corporate esteja ativa no sistema). |
| 12 | Internauta | A classe representa um internauta geral do sistema. |