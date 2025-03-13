## 2.1 - Padrões de Projeto

> [!NOTE]
> Nesta seção serão abordadas as regras de desenvolvimento de projeto da equipe. Onde será explicado como a equipe se organizou para desenvolver o produto. Essa seção contará com os seguintes tópicos:


- <a href="#branchs">Padrão para Criação de Branches </a>
- <a href="#commits">Padrão para Criação de Commits </a>
- <a href="#endpoint">Padrão de Documentação de Endpoints </a>
- <a href="#createpr">Padrão para Criação de PR (Pull Request) </a>
- <a href="#reviewpr">Regras de review de PR (Pull Request) </a>
- <a href="#task">Regras de Criação de Task </a>
- <a href="#userstory">Regras de Criação de User Story </a>


## 2.2 - Padrão para Criação de Branches <a id="branchs"></a>
Para uma melhor rastreabilidade e análise das tasks realizadas, foi definido um padrão ao criar novas branches, as mesmas levam o tipo, o título, e o id da task que está no scrum board.

### 2.2.1 Git Flow  

O Git Flow é um jeito popular de organizar o trabalho em equipes que criam software. Ele ajuda a controlar as diferentes versões do código de forma eficiente. Esse modelo é ótimo para projetos que precisam seguir um padrão de versionamento ou que precisam manter várias versões do software ao mesmo tempo.

No entanto, como o próprio criador do Git Flow aponta, esse modelo pode não ser o melhor para projetos que precisam de entregas constantes. Isso acontece porque ele cria ramificações que duram muito tempo, o que pode complicar o processo de entrega contínua.

A equipe decidiu usar o Git Flow porque tem muitos colaboradores fazendo alterações no código e precisa seguir um cronograma de entregas.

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

Tag Branch | Titulo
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

## 2.3 - Padrão para Criação de Commits <a id="commits"></a>
Para melhor organização do time, foi criado um padrão que deve ser seguido na criação de commits. Esse padrão tem como objetivo facilitar o entendimento das alterações feitas nos trechos de código, promovendo agilidade na rastreabilidade de possíveis erros durante o desenvolvimento do projeto.

O padrão segue o seguinte modelo:

`<gitmoji> <tipo>: <descrição>`

Exemplo:

`✨ (feat): add JWT support for user login`

Segue abaixo as tags e seus respectivos tipos de commit:

Tag Commit | Titulo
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
merge | Merge

### 2.3.1 Instalação do gitmoji-cli

### 2.3.1.1 Instale o Node.js e npm (se ainda não tiver):
O `gitmoji-cli` é uma ferramenta baseada em Node.js, então você precisa do Node.js e do npm instalados.

- Baixe e instale o Node.js a partir do site oficial: [https://nodejs.org/](https://nodejs.org/).

### 2.3.1.2 Instale o gitmoji-cli globalmente:
Abra o terminal e execute o seguinte comando:

```bash
npm i -g gitmoji-cli
```

Isso instalará o `gitmoji-cli` globalmente no seu sistema, permitindo que você o use em qualquer projeto.

---

## 2.3.2 Configuração e Uso do gitmoji-cli

Para configurar o `gitmoji-cli` de acordo, siga os passos abaixo:

2.3.2.1  **Execute o comando de configuração global**:
   Abra o terminal e execute o seguinte comando para iniciar a configuração:

   ```bash
   gitmoji -g
   ```

2.3.2.2 **Habilitar "git add ." automático**:
   O `gitmoji-cli` perguntará se você deseja habilitar o `git add .` automático. Escolha a opção que melhor se adapta ao seu fluxo de trabalho.

   ```plaintext
   Enable automatic "git add ." (y/N) -> N
   ```

   - **Recomendação**: Escolha `N` (Não) para manter o controle manual sobre quais arquivos são adicionados ao staging area.

2.3.2.3 **Selecione como os emojis devem ser usados nos commits**:
   Você será questionado sobre como os emojis devem ser exibidos nos commits. Use as setas do teclado para selecionar a opção desejada.

   ```plaintext
   Select how emojis should be used in commits (Use arrow keys):
   ❯ 😄 
     :smile:
   ```

   - **Recomendação**: Escolha a opção com emojis visuais (`😄`) para melhorar a legibilidade.

2.3.2.4 **Habilitar prompt de escopo**:
   O `gitmoji-cli` perguntará se você deseja habilitar o prompt de escopo. Isso permite adicionar um escopo ao commit (por exemplo, `feat(login):`).

   ```plaintext
   Enable scope prompt (Y/n) -> Y
   ```

   - **Recomendação**: Escolha `Y` (Sim) para adicionar contexto ao commit.

2.3.2.5 **Habilitar prompt de mensagem**:
   Você será questionado se deseja habilitar o prompt de mensagem, que permite adicionar uma descrição detalhada ao commit.

   ```plaintext
   Enable message prompt (Y/n) -> Y
   ```

   - **Recomendação**: Escolha `Y` (Sim) para garantir que todos os commits tenham uma descrição clara.

2.3.2.6 **Capitalizar o título do commit**:
   Por fim, o `gitmoji-cli` perguntará se você deseja capitalizar o título do commit (ou seja, a primeira letra em maiúscula).

   ```plaintext
   Capitalize title (Y/n) -> Y
   ```

   - **Recomendação**: Escolha `Y` (Sim) para manter a padronização do seu projeto.

---

### 2.3.3 Exemplo de Configuração Completa

Aqui está um exemplo de como a configuração pode ser realizada:

```bash
$ gitmoji -g
? Enable automatic "git add ." (y/N) -> N
? Select how emojis should be used in commits:
  ❯ 😄 
    :smile:
? Enable scope prompt (Y/n) -> Y
? Enable message prompt (Y/n) -> Y
? Capitalize title (Y/n) -> Y
```

O `gitmoji-cli` guiará você por um prompt interativo de configuração:

1. Escolha o tipo de commit (feat, fix, docs, etc.).
2. Selecione o emoji correspondente.
3. Adicione uma descrição clara e concisa.


### 2.3.4 Criando um commit com gitmoji-cli:
Para criar um commit, use o comando:

```bash
gitmoji -c
```

O `gitmoji-cli` guiará você por um prompt interativo:

1. Escolha o tipo de commit (feat, fix, docs, etc.).
2. Selecione o emoji correspondente.
3. Adicione uma descrição clara e concisa.

#### Exemplo de uso:

```bash
$ gitmoji -c
? Choose a gitmoji: ✨ - sparkles
? Enter the commit title: feat
? Enter the commit message: add JWT support for user login
```

## 2.4 - Padrão de Documentação de Endpoints <a id="endpoint"></a>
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

## 2.5 - Padrão para Criação de PR (Pull Request) <a id="createpr"></a>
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

## 2.8 - Regras de Criação de User Story <a id="userstory"></a>
Para garantir um desenvolvimento mais ágil e eficiente, criamos um modelo padronizado de User Stories. O objetivo é fornecer um exemplo claro e explicar a razão por trás dessa estrutura.

A definição padronizada das User Stories facilita a comunicação entre os membros da equipe, garantindo que todos compreendam as necessidades do usuário e os critérios necessários para a entrega. 
```
Título  
Descrição: Deve seguir a estrutura "Eu, como [tipo de usuário], desejo [ação] para [objetivo/valor de negócio]", garantindo clareza na necessidade do usuário.  

Definition of Ready (DoR): Lista dos critérios que devem estar prontos antes de iniciar o desenvolvimento, como estrutura de banco de dados, ambientes configurados, e dependências resolvidas.  
Definition of Done (DoD): Condições que devem ser atendidas para que a User Story seja considerada concluída, incluindo implementação, testes, e validação do usuário.  
```