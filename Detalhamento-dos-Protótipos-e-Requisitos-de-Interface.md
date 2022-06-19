##  Interface de usuário [Página de Início]

### Leiaute sugerido

![pagina-inicio](https://user-images.githubusercontent.com/70493951/172970199-34797b6b-f678-42d8-b989-6d15732e8679.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Pesquisar | Usuário busca por Startup ou Corporate | Caracteres alfanuméricos | Texto | Campo com máximo de 40 caracteres|

### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Realizar Busca | Faz consulta a partir do nome informado pelo usuário | Não se aplica |  
| 2 | Início | Item Menu que direciona para página inicial do site | Não se aplica | 
| 3 | Agenda | Item Menu que direciona para página da agenda e solicitações de reunião do site | Se usuário não estiver logado, o item Agenda direcionará para página de login | 
| 4 | Perfil | Ícone Menu que direciona para página do perfil pessoal da Startup ou Corporate | Se usuário não estiver logado, o item Perfil direcionará para página de login |
| 5 | Login | Ícone Menu que direciona para página de login | Se usuário estiver logado, o ícone "Sair" aparecerá | 

##  Interface de usuário [Cadastro Startup]

### Leiaute sugerido

![cadastro-startup-1](https://user-images.githubusercontent.com/70493951/172965468-aba39a35-9a7a-43c9-9054-93d742fafbd7.png)
![cadastro-2](https://user-images.githubusercontent.com/70493951/172966200-9d6d9d57-1345-4fe4-8830-38fd5f01f1fb.png)
![cadastro-3](https://user-images.githubusercontent.com/70493951/172966229-8a8b8cf0-6d6e-4046-9059-afbab96f4253.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Login | Login do usuário | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, máximo 20 caracteres |
| 2 | Senha | Senha do usuário | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, mínimo 8 caracteres |
| 3 | Nome | Nome da Startup | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, máximo 40 caracteres |
| 4 | Seleção de Startup ou Corporate | Seleção do tipo de cadastro | Startup ou Corporate | Caixa de Seleção | Não se aplica |
| 5 | Descrição | Descrição da Startup | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, máximo 1500 caracteres |
| 6 | Resumo | Resumo do Serviço Prestado pela Startup | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, máximo 500 caracteres |
| 7 | Descrição | Descrição do Serviço Prestado pela Startup | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, máximo 1000 caracteres |
| 8 | Anexar Logo | Anexar Logo da Startup | Arquivo .png | Imagem | Campo de preenchimento obrigatório, apenas um arquivo .png |
| 9 | Anexar Arquivos | Anexar Arquivos da Startup | Arquivo .pdf | Documento | Campo de preenchimento obrigatório, apenas arquivos .pdf |

### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Cadastrar | Confirma cadastro | Não se aplica | 
| 2 | Cancelar | Cancela a solicitação de cadastro e limpa os campos preenchidos na interface | Não se aplica |  

##  Interface de usuário [Cadastro Corporate]

### Leiaute sugerido

![cadastro-corporate-1](https://user-images.githubusercontent.com/70493951/172967994-96d262b0-d2b7-4a06-b4c6-e6b5900f9c94.png)
![cadastro-corporate-2](https://user-images.githubusercontent.com/70493951/172967996-49b47dd8-4088-447f-bcdf-44b87b5fd12d.png)
![cadastro-corporate-3](https://user-images.githubusercontent.com/70493951/172969768-fc1427c2-0685-437b-ae6f-cee76a82fe48.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Login | Login do usuário | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, máximo 20 caracteres |
| 2 | Senha | Senha do usuário | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, mínimo 8 caracteres |
| 3 | Nome | Nome da Corporate | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, máximo 40 caracteres |
| 4 | Seleção de Startup ou Corporate | Seleção do tipo de cadastro | Startup ou Corporate | Caixa de Seleção | Não se aplica |
| 5 | Descrição | Descrição da Corporate | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, máximo 1500 caracteres |
| 6 | Resumo | Resumo do Serviço Prestado pela Corporate | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, máximo 500 caracteres |
| 7 | Descrição | Descrição do Serviço Prestado pela Corporate | Caracteres alfanuméricos | Texto | Campo de preenchimento obrigatório, máximo 1000 caracteres |
| 8 | Anexar Logo | Anexar Logo da Corporate | Arquivo .png | Imagem | Campo de preenchimento obrigatório, apenas um arquivo .png |
| 9 | Anexar Arquivos | Anexar Arquivos da Corporate | Arquivo .pdf | Documento | Campo de preenchimento obrigatório, apenas arquivos .pdf |

### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Cadastrar | Confirma cadastro | Não se aplica | 
| 2 | Cancelar | Cancela a solicitação de cadastro e limpa os campos preenchidos na interface | Não se aplica |

##  Interface de usuário [Busca]

### Leiaute sugerido

![busca](https://user-images.githubusercontent.com/70493951/172967992-6c4d7644-8123-4a84-944b-637279f8a471.png)
![busca2](https://user-images.githubusercontent.com/70493951/172971138-3c34b09e-ce8b-4832-8444-b5f0b1ee0315.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Pesquisar | Usuário busca por Startup ou Corporate | Caracteres alfanuméricos | Texto | Campo com máximo de 40 caracteres|

### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Realizar Busca | Faz consulta a partir do nome informado pelo usuário | Não se aplica | 
| 2 | Card Startup/Corporate | Permite acessar perfil da Startup ou Corporate a partir dos resultados da pesquisa | Não se aplica |  
| 3 | Início | Item Menu que direciona para página inicial do site | Não se aplica | 
| 4 | Agenda | Item Menu que direciona para página da agenda e solicitações de reunião do site | Se usuário não estiver logado, o item Agenda direcionará para página de login | 
| 5 | Perfil | Ícone Menu que direciona para página do perfil pessoal da Startup ou Corporate | Se usuário não estiver logado, o item Perfil direcionará para página de login |
| 6 | Login | Ícone Menu que direciona para página de login | Se usuário estiver logado, o ícone "Sair" aparecerá | 

##  Interface de usuário [Perfil da Startup]

### Leiaute sugerido

![perfil-startup-1](https://user-images.githubusercontent.com/70493951/172970580-86ecb376-ac84-4bd4-9187-c245f90e230d.png)
![perfil-startup-2](https://user-images.githubusercontent.com/70493951/172970583-1c1bd00e-20c4-483f-8a5c-46ed82755813.png)
![perfil-startup-3](https://user-images.githubusercontent.com/70493951/172970585-71b986dd-412b-44ac-979d-d11900ce75a8.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Pesquisar | Usuário busca por Startup ou Corporate | Caracteres alfanuméricos | Texto | Campo com máximo de 40 caracteres|

### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Realizar Busca | Faz consulta a partir do nome informado pelo usuário | Não se aplica |  
| 2 | Início | Item Menu que direciona para página inicial do site | Não se aplica | 
| 3 | Agenda | Item Menu que direciona para página da agenda e solicitações de reunião do site | Se usuário não estiver logado, o item Agenda direcionará para página de login | 
| 4 | Perfil | Ícone Menu que direciona para página do perfil pessoal da Startup ou Corporate | Se usuário não estiver logado, o item Perfil direcionará para página de login |
| 5 | Login | Ícone Menu que direciona para página de login | Se usuário estiver logado, o ícone "Sair" aparecerá |   
| 6 | Editar | Permite a edição de determinados dados do perfil da Startup | Comando aparece apenas para perfil pessoal da Startup que estiver logado e acessando o próprio perfil | 
| 7 | Agendar Reunião | Permite realizar solicitação de reunião com a Startup | Comando aparece apenas para perfis de Startup diferentes do usuário logado |

##  Interface de usuário [Perfil da Corporate]

### Leiaute sugerido

![perfil-startup-1](https://user-images.githubusercontent.com/70493951/172970580-86ecb376-ac84-4bd4-9187-c245f90e230d.png)
![perfil-startup-2](https://user-images.githubusercontent.com/70493951/172970583-1c1bd00e-20c4-483f-8a5c-46ed82755813.png)
![perfil-startup-3](https://user-images.githubusercontent.com/70493951/172970585-71b986dd-412b-44ac-979d-d11900ce75a8.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Pesquisar | Usuário busca por Startup ou Corporate | Caracteres alfanuméricos | Texto | Campo com máximo de 40 caracteres|

### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Realizar Busca | Faz consulta a partir do nome informado pelo usuário | Não se aplica |  
| 2 | Início | Item Menu que direciona para página inicial do site | Não se aplica | 
| 3 | Agenda | Item Menu que direciona para página da agenda e solicitações de reunião do site | Se usuário não estiver logado, o item Agenda direcionará para página de login | 
| 4 | Perfil | Ícone Menu que direciona para página do perfil pessoal da Startup ou Corporate | Se usuário não estiver logado, o item Perfil direcionará para página de login |
| 5 | Login | Ícone Menu que direciona para página de login | Se usuário estiver logado, o ícone "Sair" aparecerá |   
| 6 | Editar | Permite a edição de determinados dados do perfil da Corporate | Comando aparece apenas para perfil pessoal da Corporate que estiver logado e acessando o próprio perfil | 
| 7 | Agendar Reunião | Permite realizar solicitação de reunião com a Corporate | Comando aparece apenas para perfis de Corporate diferentes do usuário logado |

##  Interface de usuário [Agenda da Startup]

### Leiaute sugerido

![agenda](https://user-images.githubusercontent.com/70493951/172970838-ddd3947e-f02f-483c-9840-7f6fdd803eb0.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Pesquisar | Usuário busca por Startup ou Corporate | Caracteres alfanuméricos | Texto | Campo com máximo de 40 caracteres|

### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Aceitar | Aceita solicitação de reunião | Não se aplica | 
| 2 | Recusar | Recusa solicitação de reunião | Não se aplica |  
| 3 | Realizar Busca | Faz consulta a partir do nome informado pelo usuário | Não se aplica | 

##  Interface de usuário [Agenda da Corporate]

### Leiaute sugerido

![agenda](https://user-images.githubusercontent.com/70493951/172970838-ddd3947e-f02f-483c-9840-7f6fdd803eb0.png)

### Campos

|#| Nome | Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|
| 1 | Pesquisar | Usuário busca por Startup ou Corporate | Caracteres alfanuméricos | Texto | Campo com máximo de 40 caracteres |

### Comandos

|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
| 1 | Aceitar | Aceita solicitação de reunião | Não se aplica | 
| 2 | Recusar | Recusa solicitação de reunião | Não se aplica |  
| 3 | Realizar Busca | Faz consulta a partir do nome informado pelo usuário | Não se aplica | 