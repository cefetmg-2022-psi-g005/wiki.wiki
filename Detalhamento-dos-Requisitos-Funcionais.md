# Detalhamento dos Requisitos Funcionais

## Diagrama de Casos de Uso (Diagrama de Contexto)

![diagrama-casos-de-uso drawio](https://user-images.githubusercontent.com/70493951/184724797-5d0fee60-73f3-4d36-a614-35d4073bc716.png)

Fonte: draw.io


![diagrama-casos-de-uso-edson](https://user-images.githubusercontent.com/70493951/184725204-3aef1909-7e3f-419d-9a3f-c38a15f3fee4.png)

Fonte: Documentação Plataforma Matchmaking - Edson Marchetti

## Descrição em Alto Nível dos Casos de Uso

|#| Código e Nome | Descrição | 
|:-:|:-|:-|
| 1 | CSU01 - Realizar login | Enumera os passos que uma Startup ou Corporate realiza no sistema para a efetuação do login. |
| 2 | CSU02 - Cadastrar perfil | Enumera os passos que uma Startup ou Corporate realiza no sistema para a realização do cadastro. |
| 3 | CSU03 - Aprovar acesso | Enumera os passos que o Administrador realiza no sistema para validar o cadastro e liberar o acesso. |
| 4 | CSU04 - Aceitar/Rejeitar reunião | Enumera os passos que uma Startup ou Corporate realiza no sistema para aceitar uma solicitação de reunião. |

## Detalhamento Essencial do Caso de uso `Realizar Login`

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

## Detalhamento Essencial do Caso de uso `Aprovar acesso`

> Precondições: Suas pré-condições é que o administrador informe os dados de login - usuário e senha - corretos, para que prossiga o processo. O principal acesso será do administrador.

> Fluxo normal:

> 1 - Autenticar Administrador.

> 2 - Administrador informa usuário e senha.

> 3 - Sistema autoriza a entrada ao sistema.

> Extensões:

> 2a - Se usuário e senha incorreto, solicitar novamente dados de login, ou recomendar a troca da senha.

## Detalhamento Essencial do Caso de uso `Aceitar/Rejeitar reunião`

> Precondições: A Startup ou Corporate deverá estar logada no sistema. Para isso, ele deve ser previamente cadastrado no sistema.

> Fluxo normal:

> 1 - O ator deve visitar o perfil da empresa, a qual pretende prestar/ solicitar serviço.

> 2 - Caso tenha se interessado pelos dados fornecidos a ela, terá que solicitar um pedido de reunião, através de um botão no canto inferior direito da tela.

> 3 - Informará data, hora e demais informações necessárias para a empresa pela qual se interessou.

> 4 - O segundo ator, que anteriormente foi objeto de interesse do primeiro, avaliará o perfil da primeira empresa.

> 5 - Se houver interesse de ambas as partes, a reunião será confirmada.

> Extensões:

> 1a - Pesquisa empresa por nome ou interesse de serviço.

> 3a - O segundo ator receberá o pedido de reunião, com devidas informações e link para o perfil da primeira empresa.

> 5a - Caso data e hora for um empecilho, tais informações poderão ser alteradas.

> 5b - Com a reunião confirmada, os dois atores receberam pelo e-mail o link para o encontro, gerado automaticamente; além de terem sua reunião marcada na agenda.

> 5c - Se não houver interesse, o pedido de reunião será cancelado.
