## 2.1 - Padrões de Projeto
Nesta seção serão abordadas as regras de desenvolvimento de projeto da equipe. Onde será explicado como a equipe se organizou para desenvolver o produto. Essa seção contará com os seguintes tópicos:


- <a href="#branchs">Padrão para Criação de Branches </a>
- <a href="#commits">Padrão para Criação de Commits </a>
- <a href="#endpoint">Padrão de Documentação de Endpoints </a>
- <a href="#createpr">Padrão para Criação de PR (Pull Request) </a>
- <a href="#reviewpr">Regras de review de PR (Pull Request) </a>
- <a href="#task">Regras de Criação de Task </a>



## 2.2 - Padrões para Criação de Branches <a id="branchs"></a>
Para uma melhor rastreabilidade e análise das tasks realizadas, foi definido um padrão ao criar novas branches, as mesmas levam o tipo, o título, e o id da task que está no scrum board.

### 2.2.1 Git Flow  

O Git Flow é um modelo de fluxo de trabalho amplamente adotado por equipes de desenvolvimento de software, pois ajuda a organizar o versionamento de código de maneira eficiente. Esse modelo é especialmente recomendado para projetos que seguem versionamento semântico (semantic versioning) ou que precisam manter suporte a múltiplas versões do software.  

Conforme destacado pelo criador do Git Flow, Vincent Driessen, esse modelo não é a melhor escolha para projetos que exigem entrega contínua. Isso ocorre porque ele gera branches de longa duração, o que pode dificultar a implementação de um fluxo de entrega contínua.  

A equipe optou pelo Git Flow devido ao grande número de colaboradores realizando commits no repositório e à necessidade de seguir um ciclo de entregas programado.

![](https://user-images.githubusercontent.com/40987398/187112231-30c0f1f1-8153-44f7-82b3-df6ff475e525.svg)

O nosso padrão segue o seguinte modelo

`tag/id_<numeroIDCard>_us_<numeroUserStory>`

`hotfix/<descreveroproblema>`

`release/v_<versao>`

Exemplo:
 
`feat/id_123_us_456` 

`hotfix/fix_payment_gateway_error`  
 
`release/v_1.0.0`  

Seguindo o modelo 'Conventional Commits':

Commit Type | Title
-- | --
feat | Features
fix | Bug Fixes
docs | Documentation
style | Styles
refactor | Code Refactoring
perf | Performance Improvements
test | Tests
build | Builds
ci | Continuous Integrations

## 2.3 - Padrões para Criação de Commits <a id="commits"></a>
Para melhor organização do time, foi criado um padrão que deve ser seguido na criação de commits. Esse padrão tem como objetivo facilitar o entendimento das alterações feitas nos trechos de código, promovendo agilidade na rastreabilidade de possíveis erros durante o desenvolvimento do projeto.

O padrão segue o seguinte modelo:

`<gitmoji> <tipo>: <descrição>`

Exemplo:

`✨ feat: add JWT support for user login`

Segue abaixo as tags e seus respectivos tipos de commit:

Commit Type | Title
-- | --
feat | Features
fix | Bug Fixes
docs | Documentation
style | Styles
refactor | Code Refactoring
perf | Performance Improvements
test | Tests
build | Builds
ci | Continuous Integrations
chore | Chores
revert | Reverts

## 2.4 - Padronização de Documentação de Endpoints <a id="endpoint"></a>
Quando estamos criando APIs com SpringBoot, é muito importante ter uma boa documentação, e o Swagger/OpenAPI nos ajuda com isso. Ele garante que as funcionalidades (ou endpoints) da nossa API sejam bem explicadas e fáceis de usar. Com essas anotações, podemos adicionar informações como um resumo do que o endpoint faz, uma descrição, detalhes dos parâmetros, possíveis códigos de resposta e exemplos.

Aqui está um exemplo de como documentar um endpoint usando @Operation e @ApiResponses:

```java
@Operation(
    summary = "Listar todos os usuários",
    description = "Retorna uma lista de usuários cadastrados. Pode ser filtrada por nome.",
    security = @SecurityRequirement(name = "BearerAuth")
)
@ApiResponses({
    @ApiResponse(
        responseCode = "200",
        description = "OK",
        content = @Content(
            schema = @Schema(implementation = User.class)
        )
    ),
    @ApiResponse(
        responseCode = "401",
        description = "Não autorizado",
        content = @Content(schema = @Schema(implementation = ErrorResponse.class))
    )
})
```

## 2.5 - Padrões para Criação de PR (Pull Request) <a id="createpr"></a>
O pull request deve ser aberto somente após a validação de todos os requisitos do card, ou seja, quando a tarefa estiver completamente finalizada.
> [!TIP]
> Embora o padrão de nomenclatura para pull requests não esteja rigidamente definido, recomendamos utilizar o nome da própria branch.

## 2.6 - Regras de review de PR (Pull Request) <a id="reviewpr"></a>
O processo de revisão é essencial para garantir a qualidade e a consistência do código. Cada pull request deve ser revisado por um membro da equipe, assegurando que as alterações seguem as regras e padrões definidos, além de avaliar o impacto das modificações no projeto.  
> [!TIP]
> Sempre que possível, a revisão deve ser realizada por um desenvolvedor que não esteve envolvido na implementação inicial. Isso ajuda a evitar vieses e proporciona uma visão externa, contribuindo para um código mais robusto e bem estruturado.

## 2.7 - Regras de Criação de Task <a id="task"></a>
Para deixar o desenvolvimento mais ágil e eficiente, criamos um "modelo de tarefas". O objetivo é servir como um exemplo e explicar por que escolhemos esse modelo. Primeiramente, é importante esclarecer que a equipe decidiu gerenciar as tarefas na plataforma Taiga.

```
Titulo
Descrição: Breve descrição do que a task deve realizar.

Critérios de Aceitação: Lista de requisitos que devem ser atendidos para que a task seja considerada concluída.
Dependências: Outras tasks, recursos ou pessoas que são necessários para a conclusão desta task.
Comentários/Notas: Espaço para observações adicionais.

Estimativa de Tempo: Tempo estimado para conclusão da task.
Prioridade: Nível de prioridade da task (ex.: alta, média, baixa).
Responsável: Nome da pessoa ou equipe responsável pela task.
Status: Estado atual da task (ex.: não iniciada, em andamento, concluída).
```