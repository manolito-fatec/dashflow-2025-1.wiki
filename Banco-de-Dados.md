# Documentação do Banco de Dados

## 1. Visão Geral

**Nome do Banco de Dados**: `dw_tasks`

**Objetivo**: Armazenar e gerenciar dados relacionados a tarefas, projetos, usuários, roles, status, epics, stories e tags, seguindo um modelo de data warehouse com suporte a SCD (Slowly Changing Dimensions) Tipo 2.

**Ferramentas de Acesso**:

- **Ferramentas de Gerenciamento de Banco de Dados**: pgAdmin  
- **Ferramentas de ORM**: Flyway (usado para migrações e versionamento do banco de dados).

---

## 2. Diagrama do Banco de Dados

### Diagrama ER (Entidade-Relacionamento)

O diagrama ER representa as tabelas e seus relacionamentos, incluindo chaves primárias (PK), chaves estrangeiras (FK) e relacionamentos (1:1, 1:N, N:N).

**Ferramentas para Criar Diagramas**:
- Draw.io

![Diagrama ER](https://media-protected.taiga.io/attachments/3/7/3/5/75798a094ca6d6af33cbbc03e65fd3ae7a100e26383cc0c2c3277495093d/dw_v2drawio.png?token=aAoYIQ%3ADBHn05z9YjSazi4gvIpwtfkoWp0XlM3lvecqH8048SCXXSG1FJbsDZstUeeUsnEhXg43XFrkSwCrAI61pwS3UA#_taiga-refresh=task:3796939)

---

## 3. Descrição das Tabelas

### Tabela `tools`

**Descrição**: Armazena informações sobre as ferramentas utilizadas no sistema.

**Colunas**:

| Nome        | Tipo      | Tamanho | Obrigatório | Chave  | Descrição                              |
|-------------|-----------|---------|-------------|--------|----------------------------------------|
| tool_id     | SERIAL    | -       | SIM         | PK     | ID único da ferramenta.                |
| seq         | INT       | -       | SIM         | -      | Sequência para controle de versão.     |
| tool_name   | VARCHAR   | 255     | SIM         | -      | Nome da ferramenta.                    |
| start_date  | DATE      | -       | SIM         | -      | Data de início da versão.              |
| end_date    | DATE      | -       | NÃO         | -      | Data de término da versão.             |
| is_active   | BOOLEAN   | -       | SIM         | -      | Indica se a ferramenta está ativa.     |
| is_current  | BOOLEAN   | -       | SIM         | -      | Indica se é a versão atual.            |

**Regras de Negócio**:
- O campo `tool_name` deve ser único para cada ferramenta.
- O campo `seq` é incrementado automaticamente para novas versões da mesma ferramenta.

---

### Tabela `roles`

**Descrição**: Armazena informações sobre as roles (papéis) dos usuários no sistema.

**Colunas**:

| Nome         | Tipo      | Tamanho | Obrigatório | Chave  | Descrição                              |
|--------------|-----------|---------|-------------|--------|----------------------------------------|
| role_id      | SERIAL    | -       | SIM         | PK     | ID único da role.                      |
| seq          | INT       | -       | SIM         | -      | Sequência para controle de versão.     |
| original_id  | TEXT      | -       | SIM         | -      | ID original da role.                   |
| tool_id      | INT       | -       | SIM         | FK     | ID da ferramenta associada.            |
| role_name    | VARCHAR   | 255     | SIM         | -      | Nome da role.                          |
| description  | TEXT      | -       | NÃO         | -      | Descrição da role.                     |
| start_date   | DATE      | -       | SIM         | -      | Data de início da versão.              |
| end_date     | DATE      | -       | NÃO         | -      | Data de término da versão.             |
| is_active    | BOOLEAN   | -       | SIM         | -      | Indica se a role está ativa.           |
| is_current   | BOOLEAN   | -       | SIM         | -      | Indica se é a versão atual.            |

**Regras de Negócio**:
- O campo `original_id` deve ser único para cada role.
- O campo `seq` é incrementado automaticamente para novas versões da mesma role.

---

### Tabela `users`

**Descrição**: Armazena informações sobre os usuários do sistema.

**Colunas**:

| Nome         | Tipo      | Tamanho | Obrigatório | Chave  | Descrição                              |
|--------------|-----------|---------|-------------|--------|----------------------------------------|
| user_id      | SERIAL    | -       | SIM         | PK     | ID único do usuário.                   |
| seq          | INT       | -       | SIM         | -      | Sequência para controle de versão.     |
| original_id  | TEXT      | -       | SIM         | -      | ID original do usuário.                |
| tool_id      | INT       | -       | SIM         | FK     | ID da ferramenta associada.            |
| user_name    | VARCHAR   | 255     | SIM         | -      | Nome do usuário.                       |
| email        | VARCHAR   | 255     | SIM         | -      | E-mail do usuário.                     |
| description  | TEXT      | -       | NÃO         | -      | Descrição do usuário.                  |
| start_date   | DATE      | -       | SIM         | -      | Data de início da versão.              |
| end_date     | DATE      | -       | NÃO         | -      | Data de término da versão.             |
| is_active    | BOOLEAN   | -       | SIM         | -      | Indica se o usuário está ativo.        |
| is_current   | BOOLEAN   | -       | SIM         | -      | Indica se é a versão atual.            |

**Regras de Negócio**:
- O campo `email` deve ser único para cada usuário.
- O campo `seq` é incrementado automaticamente para novas versões do mesmo usuário.

---

### Tabela `user_role`

**Descrição**: Relaciona usuários com suas respectivas roles.

**Colunas**:

| Nome     | Tipo   | Tamanho | Obrigatório | Chave  | Descrição                |
|----------|--------|---------|-------------|--------|--------------------------|
| role_id  | INT    | -       | SIM         | FK     | ID da role.              |
| user_id  | INT    | -       | SIM         | FK     | ID do usuário.           |

**Regras de Negócio**:
- Um usuário pode ter várias roles, e uma role pode ser atribuída a vários usuários (relacionamento N:N).

---

### Tabela `projects`

**Descrição**: Armazena informações sobre os projetos.

**Colunas**:

| Nome          | Tipo      | Tamanho | Obrigatório | Chave  | Descrição                              |
|---------------|-----------|---------|-------------|--------|----------------------------------------|
| project_id    | SERIAL    | -       | SIM         | PK     | ID único do projeto.                   |
| seq           | INT       | -       | SIM         | -      | Sequência para controle de versão.     |
| original_id   | TEXT      | -       | SIM         | -      | ID original do projeto.                |
| tool_id       | INT       | -       | SIM         | FK     | ID da ferramenta associada.            |
| project_name  | VARCHAR   | 255     | SIM         | -      | Nome do projeto.                       |
| description   | TEXT      | -       | NÃO         | -      | Descrição do projeto.                  |
| start_date    | DATE      | -       | SIM         | -      | Data de início da versão.              |
| end_date      | DATE      | -       | NÃO         | -      | Data de término da versão.             |
| is_finished   | BOOLEAN   | -       | NÃO         | -      | Indica se o projeto está finalizado.   |
| is_active     | BOOLEAN   | -       | SIM         | -      | Indica se o projeto está ativo.        |
| is_current    | BOOLEAN   | -       | SIM         | -      | Indica se é a versão atual.            |

**Regras de Negócio**:
- O campo `original_id` deve ser único para cada projeto.
- O campo `seq` é incrementado automaticamente para novas versões do mesmo projeto.

---

### Tabela `status`

**Descrição**: Armazena os status possíveis para tarefas e projetos.

**Colunas**:

| Nome          | Tipo      | Tamanho | Obrigatório | Chave  | Descrição                              |
|---------------|-----------|---------|-------------|--------|----------------------------------------|
| status_id     | SERIAL    | -       | SIM         | PK     | ID único do status.                    |
| seq           | INT       | -       | SIM         | -      | Sequência para controle de versão.     |
| original_id   | TEXT      | -       | SIM         | -      | ID original do status.                 |
| tool_id       | INT       | -       | SIM         | FK     | ID da ferramenta associada.            |
| project_id    | INT       | -       | SIM         | FK     | ID do projeto associado.               |
| status_name   | VARCHAR   | 255     | SIM         | -      | Nome do status.                        |
| description   | TEXT      | -       | NÃO         | -      | Descrição do status.                   |
| start_date    | DATE      | -       | SIM         | -      | Data de início da versão.              |
| end_date      | DATE      | -       | NÃO         | -      | Data de término da versão.             |
| is_active     | BOOLEAN   | -       | SIM         | -      | Indica se o status está ativo.         |
| is_current    | BOOLEAN   | -       | SIM         | -      | Indica se é a versão atual.            |

**Regras de Negócio**:
- O campo `original_id` deve ser único para cada status.
- O campo `seq` é incrementado automaticamente para novas versões do mesmo status.

---

### Tabela `epics`

**Descrição**: Armazena informações sobre os epics (grandes funcionalidades ou objetivos) dentro de um projeto.

**Colunas**:

| Nome          | Tipo      | Tamanho | Obrigatório | Chave  | Descrição                              |
|---------------|-----------|---------|-------------|--------|----------------------------------------|
| epic_id       | SERIAL    | -       | SIM         | PK     | ID único do epic.                      |
| seq           | INT       | -       | SIM         | -      | Sequência para controle de versão.     |
| original_id   | TEXT      | -       | SIM         | -      | ID original do epic.                   |
| tool_id       | INT       | -       | SIM         | FK     | ID da ferramenta associada.            |
| project_id    | INT       | -       | SIM         | FK     | ID do projeto associado.               |
| epic_name     | VARCHAR   | 255     | SIM         | -      | Nome do epic.                          |
| description   | TEXT      | -       | NÃO         | -      | Descrição do epic.                     |
| start_date    | DATE      | -       | SIM         | -      | Data de início da versão.              |
| end_date      | DATE      | -       | NÃO         | -      | Data de término da versão.             |
| is_finished   | BOOLEAN   | -       | NÃO         | -      | Indica se o epic está finalizado.      |
| is_active     | BOOLEAN   | -       | SIM         | -      | Indica se o epic está ativo.           |
| is_current    | BOOLEAN   | -       | SIM         | -      | Indica se é a versão atual.            |

**Regras de Negócio**:
- O campo `original_id` deve ser único para cada epic.
- O campo `seq` é incrementado automaticamente para novas versões do mesmo epic.

---

### Tabela `stories`

**Descrição**: Armazena informações sobre as stories (histórias de usuário) dentro de um epic.

**Colunas**:

| Nome          | Tipo      | Tamanho | Obrigatório | Chave  | Descrição                              |
|---------------|-----------|---------|-------------|--------|----------------------------------------|
| story_id      | SERIAL    | -       | SIM         | PK     | ID único da story.                     |
| seq           | INT       | -       | SIM         | -      | Sequência para controle de versão.     |
| original_id   | TEXT      | -       | SIM         | -      | ID original da story.                  |
| tool_id       | INT       | -       | SIM         | FK     | ID da ferramenta associada.            |
| project_id    | INT       | -       | SIM         | FK     | ID do projeto associado.               |
| epic_id       | INT       | -       | SIM         | FK     | ID do epic associado.                  |
| story_name    | VARCHAR   | 255     | SIM         | -      | Nome da story.                         |
| description   | TEXT      | -       | NÃO         | -      | Descrição da story.                    |
| start_date    | DATE      | -       | SIM         | -      | Data de início da versão.              |
| end_date      | DATE      | -       | NÃO         | -      | Data de término da versão.             |
| is_finished   | BOOLEAN   | -       | NÃO         | -      | Indica se a story está finalizada.     |
| is_active     | BOOLEAN   | -       | SIM         | -      | Indica se a story está ativa.          |
| is_current    | BOOLEAN   | -       | SIM         | -      | Indica se é a versão atual.            |

**Regras de Negócio**:
- O campo `original_id` deve ser único para cada story.
- O campo `seq` é incrementado automaticamente para novas versões da mesma story.

---

### Tabela `dates`

**Descrição**: Armazena informações sobre datas, incluindo detalhes como dia, mês, ano, trimestre, etc.

**Colunas**:

| Nome          | Tipo      | Tamanho | Obrigatório | Chave  | Descrição                              |
|---------------|-----------|---------|-------------|--------|----------------------------------------|
| date_id       | SERIAL    | -       | SIM         | PK     | ID único da data.                      |
| date_date     | DATE      | -       | SIM         | -      | Data no formato YYYY-MM-DD.            |
| month         | INT       | -       | SIM         | -      | Mês (1-12).                            |
| year          | INT       | -       | SIM         | -      | Ano.                                   |
| quarter       | INT       | -       | SIM         | -      | Trimestre (1-4).                       |
| day_of_week   | INT       | -       | SIM         | -      | Dia da semana (1-7).                   |
| day_of_month  | INT       | -       | SIM         | -      | Dia do mês (1-31).                     |
| day_of_year   | INT       | -       | SIM         | -      | Dia do ano (1-366).                    |
| is_weekend    | BOOLEAN   | -       | SIM         | -      | Indica se é fim de semana.             |

**Regras de Negócio**:
- A tabela é preenchida automaticamente com datas de 2020 a 2099.

---

### Tabela `tags`

**Descrição**: Armazena informações sobre tags que podem ser associadas a tarefas.

**Colunas**:

| Nome          | Tipo      | Tamanho | Obrigatório | Chave  | Descrição                              |
|---------------|-----------|---------|-------------|--------|----------------------------------------|
| tag_id        | SERIAL    | -       | SIM         | PK     | ID único da tag.                       |
| seq           | INT       | -       | SIM         | -      | Sequência para controle de versão.     |
| original_id   | TEXT      | -       | SIM         | -      | ID original da tag.                    |
| tool_id       | INT       | -       | SIM         | FK     | ID da ferramenta associada.            |
| tag_name      | VARCHAR   | 255     | SIM         | -      | Nome da tag.                           |
| description   | TEXT      | -       | NÃO         | -      | Descrição da tag.                      |
| start_date    | DATE      | -       | SIM         | -      | Data de início da versão.              |
| end_date      | DATE      | -       | NÃO         | -      | Data de término da versão.             |
| is_active     | BOOLEAN   | -       | SIM         | -      | Indica se a tag está ativa.            |
| is_current    | BOOLEAN   | -       | SIM         | -      | Indica se é a tag atual.               |

---

### Tabela `fact_tasks`

**Descrição**: Armazena informações sobre as tarefas, relacionando-as com projetos, epics, stories, status, usuários e datas.

**Colunas**:

| Nome          | Tipo      | Tamanho | Obrigatório | Chave  | Descrição                              |
|---------------|-----------|---------|-------------|--------|----------------------------------------|
| task_id       | SERIAL    | -       | SIM         | PK     | ID único da tarefa.                    |
| original_id   | TEXT      | -       | SIM         | -      | ID original da tarefa.                 |
| status_id     | INT       | -       | SIM         | FK     | ID do status da tarefa.                |
| owner_id      | INT       | -       | SIM         | FK     | ID do dono da tarefa.                  |
| assignee_id   | INT       | -       | SIM         | FK     | ID do responsável pela tarefa.         |
| tool_id       | INT       | -       | SIM         | FK     | ID da ferramenta associada.            |
| project_id    | INT       | -       | SIM         | FK     | ID do projeto associado.               |
| epic_id       | INT       | -       | SIM         | FK     | ID do epic associado.                  |
| story_id      | INT       | -       | SIM         | FK     | ID da story associada.                 |
| created_at    | INT       | -       | SIM         | FK     | ID da data de criação.                 |
| completed_at  | INT       | -       | NÃO         | FK     | ID da data de conclusão.               |
| due_date      | INT       | -       | SIM         | FK     | ID da data de vencimento.              |
| task_name     | VARCHAR   | 255     | SIM         | -      | Nome da tarefa.                        |
| description   | TEXT      | -       | NÃO         | -      | Descrição da tarefa.                   |
| story_points  | INT       | -       | NÃO         | -      | Pontos da tarefa (estimativa).         |
| is_blocked    | BOOLEAN   | -       | NÃO         | -      | Indica se a tarefa está bloqueada.     |
| is_storyless  | BOOLEAN   | -       | NÃO         | -      | Indica se a tarefa não tem story.      |

**Regras de Negócio**:
- O campo `original_id` deve ser único para cada tarefa.
- A tarefa pode estar associada a um projeto, epic, story, status, dono e responsável.

---

### Tabela `task_tag`

**Descrição**: Relaciona tarefas com tags.

**Colunas**:

| Nome     | Tipo   | Tamanho | Obrigatório | Chave  | Descrição                |
|----------|--------|---------|-------------|--------|--------------------------|
| task_id  | INT    | -       | SIM         | FK     | ID da tarefa.            |
| tag_id   | INT    | -       | SIM         | FK     | ID da tag.               |

**Regras de Negócio**:
- Uma tarefa pode ter várias tags, e uma tag pode ser associada a várias tarefas (relacionamento N:N).

---

## 4. Funções e Triggers

### Função `manage_scd2`

**Descrição**: Gerencia o controle de versão SCD Tipo 2 para tabelas que utilizam histórico de alterações.

**Parâmetros**:
- `business_key_column`: Nome da coluna que representa a chave de negócio.

**Uso**: Utilizada em triggers para atualizar versões anteriores e inserir novas versões.

---

### Função `manage_scd2_tools`

**Descrição**: Gerencia o controle de versão SCD Tipo 2 para a tabela `tools`.

**Uso**: Utilizada em triggers para atualizar versões anteriores e inserir novas versões.

---

### Trigger `tools_scd2_trigger`

**Descrição**: Executa a função `manage_scd2_tools` antes de inserir uma nova linha na tabela `tools`.

**Uso**: Mantém o histórico de alterações na tabela `tools`.

---

### Trigger `roles_scd2_trigger`

**Descrição**: Executa a função `manage_scd2` antes de inserir uma nova linha na tabela `roles`.

**Uso**: Mantém o histórico de alterações na tabela `roles`.

---

### Trigger `users_scd2_trigger`

**Descrição**: Executa a função `manage_scd2` antes de inserir uma nova linha na tabela `users`.

**Uso**: Mantém o histórico de alterações na tabela `users`.

---

### Trigger `projects_scd2_trigger`

**Descrição**: Executa a função `manage_scd2` antes de inserir uma nova linha na tabela `projects`.

**Uso**: Mantém o histórico de alterações na tabela `projects`.

---

### Trigger `epics_scd2_trigger`

**Descrição**: Executa a função `manage_scd2` antes de inserir uma nova linha na tabela `epics`.

**Uso**: Mantém o histórico de alterações na tabela `epics`.

---

### Trigger `stories_scd2_trigger`

**Descrição**: Executa a função `manage_scd2` antes de inserir uma nova linha na tabela `stories`.

**Uso**: Mantém o histórico de alterações na tabela `stories`.

---

### Trigger `tags_scd2_trigger`

**Descrição**: Executa a função `manage_scd2` antes de inserir uma nova linha na tabela `tags`.

**Uso**: Mantém o histórico de alterações na tabela `tags`.

---

## 5. Escolha do Flyway

### Pontos Positivos do Flyway

1. **Versionamento de Banco de Dados**:
   - O Flyway permite versionar as mudanças no banco de dados por meio de scripts SQL, garantindo que todas as alterações sejam rastreáveis e reproduzíveis.

2. **Facilidade de Migração**:
   - Com o Flyway, é possível aplicar migrações de forma automática e consistente em diferentes ambientes (desenvolvimento, teste, produção).

3. **Controle de Alterações**:
   - O Flyway mantém um histórico das migrações aplicadas, facilitando a identificação de problemas e a reversão de alterações, se necessário.

4. **Integração com CI/CD**:
   - O Flyway pode ser integrado a pipelines de CI/CD, garantindo que as alterações no banco de dados sejam aplicadas de forma automatizada durante o processo de deploy.

5. **Suporte a SCD Tipo 2**:
   - O Flyway facilita a implementação de estratégias como SCD Tipo 2, permitindo a criação de tabelas e triggers para controle de versão.

6. **Compatibilidade com PostgreSQL**:
   - O Flyway é compatível com PostgreSQL, tornando-o uma escolha ideal para este projeto.``