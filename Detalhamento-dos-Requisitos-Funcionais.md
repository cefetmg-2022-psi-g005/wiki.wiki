# Detalhamento dos Requisitos Funcionais

## Diagrama de Casos de Uso (Diagrama de Contexto)

> Adicionar imagens dos diagramas neste espaço.

## Descrição em Alto Nível dos Casos de Uso

|#| Código e Nome | Descrição | 
|:-:|:-|:-|
| 1 | CSU01 - Realizar Login | Enumera os passos que uma Startup ou Corporate realiza no sistema para a realização do login. |
| 2 | CSU02 - Cadastrar perfil | Enumera os passos que uma Startup ou Corporate realiza no sistema para a realização do cadastro. |
| 3 | CSU03 - Nome |  |
| 4 | CSU04 - Nome |  |

## Detalhamento Essencial do Caso de uso `Realizar Login`

> Ator: Startup ou Corporate

> Precondições: A Startup ou Corporate deve ter sido previamente cadastrada no sistema.

> Fluxo normal:

> 1 - Startup/Corporate informa login.

> 2 - Startup/Corporate informa senha.

> 3 - Sistema valida os dados e efetua o login.

> Extensões:

> 1a - Se login incorreto, exibir mensagem de login inválido e solicitar novo login.

> 1b - Se login não for informado, solicitar o preenchimento do campo.

> 2a - Se senha incorreta, exibir mensagem de senha inválida e solicitar nova senha.

> 2b - Se senha não for informada, solicitar o preenchimento do campo.

> 3a - Se dados não forem encontrados, solicitar que a Startup/Corporate realize seu cadastro.

## Detalhamento Essencial do Caso de uso `Cadastrar perfil`

> Ator: Startup ou Corporate

> Precondições: Startup/Corporate não devem estar cadastrados no sistema.

> Fluxo normal:

> 1 - Usuário digita login.

> 2 - Usuário digita senha.

> 3 - Usuário digita nome.

> 4 - Usuário escolhe se é Startup ou Corporate.

> 5 - Usuário digita sua descrição.

> 6 - Startup - Startup cria um novo serviço prestado.

> 6 - Corporate - Corporate cria um novo contato.

> 7 - Startup - Startup digita o resumo e a descrição do trabalho.

> 7 - Corporate - Corporate digita seu nome, cargo, E-mail e telefone.

> 8 - Sistema efetua o cadastro do perfil. 

> Extensões:

> 1a - Se algum campo não for preenchido, solicitar o preenchimento do(s) campo(s).

> 2a - Dependendo do campo escolhido no fluxo 4, se abrem campos diferentes.
