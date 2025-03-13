# 5.1 - Modelagem de Dados

> [!NOTE]
> Este modelo de dados foi projetado para garantir a organização e integridade das informações do sistema. Ele estrutura a forma como os dados são armazenados.

## 5.2 - Tabelas e Descrições

Aqui está a representação das tabelas no formato solicitado, seguindo o exemplo fornecido:


## Tabela `tools`

| Coluna       | Tipo         | Descrição                                                                 |
|--------------|--------------|---------------------------------------------------------------------------|
| tool_id      | SERIAL (PK)  | Identificador único da ferramenta                                         |
| seq          | INT          | Sequência usada para controle de versão (SCD2)                            |
| tool_name    | VARCHAR(255) | Nome da ferramenta                                                        |
| start_date   | DATE         | Data de início da versão atual da ferramenta                              |
| end_date     | DATE         | Data de término da versão (se não for a versão atual)                     |
| is_active    | BOOLEAN      | Indica se a ferramenta está ativa                                         |
| is_current   | BOOLEAN      | Indica se esta é a versão atual da ferramenta                             |


## Tabela `roles`

| Coluna        | Tipo         | Descrição                                                                 |
|---------------|--------------|---------------------------------------------------------------------------|
| role_id       | SERIAL (PK)  | Identificador único da função                                             |
| seq           | INT          | Sequência usada para controle de versão (SCD2)                            |
| original_id   | TEXT         | Identificador original da função (usado para rastrear mudanças)           |
| tool_id       | INT          | Chave estrangeira para a ferramenta à qual a função pertence              |
| role_name     | VARCHAR(255) | Nome da função                                                            |
| description   | TEXT         | Descrição da função                                                       |
| start_date    | DATE         | Data de início da versão atual da função                                  |
| end_date      | DATE         | Data de término da versão (se não for a versão atual)                     |
| is_active     | BOOLEAN      | Indica se a função está ativa                                             |
| is_current    | BOOLEAN      | Indica se esta é a versão atual da função                                 |


## Tabela `users`

| Coluna        | Tipo         | Descrição                                                                 |
|---------------|--------------|---------------------------------------------------------------------------|
| user_id       | SERIAL (PK)  | Identificador único do usuário                                            |
| seq           | INT          | Sequência usada para controle de versão (SCD2)                            |
| original_id   | TEXT         | Identificador original do usuário (usado para rastrear mudanças)          |
| tool_id       | INT          | Chave estrangeira para a ferramenta à qual o usuário pertence             |
| user_name     | VARCHAR(255) | Nome do usuário                                                           |
| email         | VARCHAR(255) | E-mail do usuário                                                         |
| description   | TEXT         | Descrição do usuário                                                      |
| start_date    | DATE         | Data de início da versão atual do usuário                                 |
| end_date      | DATE         | Data de término da versão (se não for a versão atual)                     |
| is_active     | BOOLEAN      | Indica se o usuário está ativo                                            |
| is_current    | BOOLEAN      | Indica se esta é a versão atual do usuário                                |


## Tabela `user_role`

| Coluna        | Tipo         | Descrição                                                                 |
|---------------|--------------|---------------------------------------------------------------------------|
| role_id       | INT          | Chave estrangeira para a função                                           |
| user_id       | INT          | Chave estrangeira para o usuário                                          |


## Tabela `projects`

| Coluna        | Tipo         | Descrição                                                                 |
|---------------|--------------|---------------------------------------------------------------------------|
| project_id    | SERIAL (PK)  | Identificador único do projeto                                            |
| seq           | INT          | Sequência usada para controle de versão (SCD2)                            |
| original_id   | TEXT         | Identificador original do projeto (usado para rastrear mudanças)          |
| tool_id       | INT          | Chave estrangeira para a ferramenta à qual o projeto pertence             |
| project_name  | VARCHAR(255) | Nome do projeto                                                           |
| description   | TEXT         | Descrição do projeto                                                      |
| start_date    | DATE         | Data de início da versão atual do projeto                                 |
| end_date      | DATE         | Data de término da versão (se não for a versão atual)                     |
| is_finished   | BOOLEAN      | Indica se o projeto foi concluído                                         |
| is_active     | BOOLEAN      | Indica se o projeto está ativo                                            |
| is_current    | BOOLEAN      | Indica se esta é a versão atual do projeto                                |


## Tabela `status`

| Coluna        | Tipo         | Descrição                                                                 |
|---------------|--------------|---------------------------------------------------------------------------|
| status_id     | SERIAL (PK)  | Identificador único do status                                             |
| seq           | INT          | Sequência usada para controle de versão (SCD2)                            |
| original_id   | TEXT         | Identificador original do status (usado para rastrear mudanças)           |
| tool_id       | INT          | Chave estrangeira para a ferramenta à qual o status pertence              |
| project_id    | INT          | Chave estrangeira para o projeto ao qual o status pertence                |
| status_name   | VARCHAR(255) | Nome do status                                                            |
| description   | TEXT         | Descrição do status                                                       |
| start_date    | DATE         | Data de início da versão atual do status                                  |
| end_date      | DATE         | Data de término da versão (se não for a versão atual)                     |
| is_active     | BOOLEAN      | Indica se o status está ativo                                             |
| is_current    | BOOLEAN      | Indica se esta é a versão atual do status                                 |


## Tabela `epics`

| Coluna        | Tipo         | Descrição                                                                 |
|---------------|--------------|---------------------------------------------------------------------------|
| epic_id       | SERIAL (PK)  | Identificador único do epic                                               |
| seq           | INT          | Sequência usada para controle de versão (SCD2)                            |
| original_id   | TEXT         | Identificador original do epic (usado para rastrear mudanças)             |
| tool_id       | INT          | Chave estrangeira para a ferramenta à qual o epic pertence                |
| project_id    | INT          | Chave estrangeira para o projeto ao qual o epic pertence                  |
| epic_name     | VARCHAR(255) | Nome do epic                                                              |
| description   | TEXT         | Descrição do epic                                                         |
| start_date    | DATE         | Data de início da versão atual do epic                                    |
| end_date      | DATE         | Data de término da versão (se não for a versão atual)                     |
| is_finished   | BOOLEAN      | Indica se o epic foi concluído                                            |
| is_active     | BOOLEAN      | Indica se o epic está ativo                                               |
| is_current    | BOOLEAN      | Indica se esta é a versão atual do epic                                   |


## Tabela `stories`

| Coluna        | Tipo         | Descrição                                                                 |
|---------------|--------------|---------------------------------------------------------------------------|
| story_id      | SERIAL (PK)  | Identificador único da história                                           |
| seq           | INT          | Sequência usada para controle de versão (SCD2)                            |
| original_id   | TEXT         | Identificador original da história (usado para rastrear mudanças)         |
| tool_id       | INT          | Chave estrangeira para a ferramenta à qual a história pertence            |
| project_id    | INT          | Chave estrangeira para o projeto ao qual a história pertence              |
| epic_id       | INT          | Chave estrangeira para o epic ao qual a história pertence                 |
| story_name    | VARCHAR(255) | Nome da história                                                          |
| description   | TEXT         | Descrição da história                                                     |
| start_date    | DATE         | Data de início da versão atual da história                                |
| end_date      | DATE         | Data de término da versão (se não for a versão atual)                     |
| is_finished   | BOOLEAN      | Indica se a história foi concluída                                        |
| is_active     | BOOLEAN      | Indica se a história está ativa                                           |
| is_current    | BOOLEAN      | Indica se esta é a versão atual da história                               |


## Tabela `dates`

| Coluna        | Tipo         | Descrição                                                                 |
|---------------|--------------|---------------------------------------------------------------------------|
| date_id       | SERIAL (PK)  | Identificador único da data                                               |
| date_date     | DATE         | Data no formato `YYYY-MM-DD`                                              |
| month         | INT          | Mês da data                                                               |
| year          | INT          | Ano da data                                                               |
| quarter       | INT          | Trimestre da data                                                         |
| day_of_week   | INT          | Dia da semana (1-7, onde 1 é segunda-feira)                               |
| day_of_month  | INT          | Dia do mês                                                                |
| day_of_year   | INT          | Dia do ano                                                                |
| is_weekend    | BOOLEAN      | Indica se a data é um fim de semana                                       |


## Tabela `tags`

| Coluna        | Tipo         | Descrição                                                                 |
|---------------|--------------|---------------------------------------------------------------------------|
| tag_id        | SERIAL (PK)  | Identificador único da etiqueta                                           |
| seq           | INT          | Sequência usada para controle de versão (SCD2)                            |
| original_id   | TEXT         | Identificador original da etiqueta (usado para rastrear mudanças)         |
| tool_id       | INT          | Chave estrangeira para a ferramenta à qual a etiqueta pertence            |
| tag_name      | VARCHAR(255) | Nome da etiqueta                                                          |
| description   | TEXT         | Descrição da etiqueta                                                     |
| start_date    | DATE         | Data de início da versão atual da etiqueta                                |
| end_date      | DATE         | Data de término da versão (se não for a versão atual)                     |
| is_active     | BOOLEAN      | Indica se a etiqueta está ativa                                           |
| is_current    | BOOLEAN      | Indica se esta é a versão atual da etiqueta                               |


## Tabela `task_tag`

| Coluna        | Tipo         | Descrição                                                                 |
|---------------|--------------|---------------------------------------------------------------------------|
| task_id       | INT          | Chave estrangeira para a tarefa                                           |
| tag_id        | INT          | Chave estrangeira para a etiqueta                                         |


## Tabela `fact_tasks`

| Coluna        | Tipo         | Descrição                                                                 |
|---------------|--------------|---------------------------------------------------------------------------|
| task_id       | SERIAL (PK)  | Identificador único da tarefa                                             |
| original_id   | TEXT         | Identificador original da tarefa                                          |
| status_id     | INT          | Chave estrangeira para o status da tarefa                                 |
| owner_id      | INT          | Chave estrangeira para o usuário proprietário da tarefa                   |
| assignee_id   | INT          | Chave estrangeira para o usuário responsável pela tarefa                  |
| tool_id       | INT          | Chave estrangeira para a ferramenta à qual a tarefa pertence              |
| project_id    | INT          | Chave estrangeira para o projeto ao qual a tarefa pertence                |
| epic_id       | INT          | Chave estrangeira para o epic ao qual a tarefa pertence                   |
| story_id      | INT          | Chave estrangeira para a história à qual a tarefa pertence                |
| created_at    | INT          | Chave estrangeira para a data de criação da tarefa                        |
| completed_at  | INT          | Chave estrangeira para a data de conclusão da tarefa                      |
| due_date      | INT          | Chave estrangeira para a data de vencimento da tarefa                     |
| task_name     | VARCHAR(255) | Nome da tarefa                                                            |
| description   | TEXT         | Descrição da tarefa                                                       |
| story_points  | INT          | Pontos de história associados à tarefa                                    |
| is_blocked    | BOOLEAN      | Indica se a tarefa está bloqueada                                         |
| is_storyless  | BOOLEAN      | Indica se a tarefa não está associada a uma história                      |





