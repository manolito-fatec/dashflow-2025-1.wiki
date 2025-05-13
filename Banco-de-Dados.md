# Documentação do Banco de Dados

# 1. Visão Geral

**Nome do Banco de Dados**: `dw_tasks`

**Objetivo**: Armazenar e gerenciar dados relacionados a tarefas, projetos, usuários, roles, status, epics, stories e tags, seguindo um modelo de data warehouse com suporte a SCD (Slowly Changing Dimensions) Tipo 2.

**Ferramentas de Acesso**:

- **Ferramentas de Gerenciamento de Banco de Dados**: pgAdmin  
- **Ferramentas de ORM**: Flyway (usado para migrações e versionamento do banco de dados).

---

# 2. Versionamento: escolha do Flyway

### Pontos Positivos do Flyway

* Permite versionar as mudanças no banco de dados por meio de scripts SQL, garantindo que todas as alterações sejam rastreáveis e reproduzíveis.
* Possibilidade de aplicar migrações de forma automática e consistente em diferentes ambientes (desenvolvimento, teste, produção).
* Controle de Alterações  mantendo um histórico das migrações aplicadas, facilitando a identificação de problemas e a reversão de alterações, se necessário.
* Pode ser integrado a pipelines de CI/CD, garantindo que as alterações no banco de dados sejam aplicadas de forma automatizada durante o processo de deploy.
* Suporte a SCD Tipo 2, facilitando a implementação de estratégias como SCD Tipo 2, permitindo a criação de tabelas e triggers para controle de versão.
* Compatibilidade com PostgreSQL, tornando-o uma escolha ideal para este projeto.``

## Como realizar o versionamento:
### 1. Atraves do Flyway Desktop
_Requisito: [Redgate Flyway Desktop](https://www.red-gate.com/products/flyway/community/download/)_

Caso seja a primeira vez realizar todos os passos, caso já tenha feito, vá direto para o passo 4.

1. Criar um selecione "New Project" 
<img src="https://github.com/user-attachments/assets/651d655e-a84a-48a1-8cd1-c11e07223b9e" width="500"/>

2. Nomei o projeto (ex: `dashflow_db_versioning`), coloque o local do arquivo, o local deve ser `src/main/resources/db/migration`), por fim selecione o tipo de banco de dados que esta sendo usado.
<img src="https://github.com/user-attachments/assets/40e67def-c335-4f99-ad8a-d5c7d83efec2" width="500"/>

3. Para realizar alterações no banco, selecione o icone de `+`
<img src="https://github.com/user-attachments/assets/1645eb92-0a98-49d3-ad5d-f3845cc23d66" width="500"/>

Após isso escolha entre "Versioned" (para alterações) e "Repeatable" (para ?) de acordo com a alteração realizada, descreva no campo "Description" qual a alteração e coloque no "Script" o comando SQL para realizar as alterações.
<!-- <img src="https://github.com/user-attachments/assets/28892269-b404-46f6-b25a-abf8225cc457" width="600"/> -->

### 2. Atraves do Intellij IDEA
