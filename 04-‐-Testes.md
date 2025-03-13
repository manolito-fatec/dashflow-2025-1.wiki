## 4.1 Introdução

> [!NOTE]
> Este documento define as regras e orientações para os testes, incluindo testes individuais e testes que combinam várias partes do sistema.

- <a href="#testes1">Como e Quais Testes Serão Implementados </a>
- <a href="#testes2">Padrões para Criação de Testes </a>
- <a href="#testes3">Padrões para Execução de Testes </a>
- <a href="#testes4">Processo de Testes </a>
- <a href="#testes5">Estrutura do ambiente de Teste </a>

## 4.2 Como e Quais Testes Serão Implementados <a id="testes1"></a>
O projeto irá usar dois tipos de testes: os testes unitários e os testes de integração. Este documento explica como vamos criar e realizar esses testes. Ele inclui informações sobre quem vai fazer cada parte, quando os testes devem ser feitos, quais ferramentas serão necessárias, como será o processo e as orientações para lidar com problemas.

## 4.3 Padrões para Criação de Testes <a id="testes2"></a>
### 4.3.1 Responsabilidade pela Criação
- **Desenvolvedores**: Responsáveis pelos testes unitários das funcionalidades que implementarem.
- **Testador**: Responsáveis pelos testes de integração, garantindo a validação das interações entre módulos.

### 4.3.2 Momento de Criação
- Os testes devem ser criados logo após a finalização do método/feature. Nos casos de testes unitários é importante testar a menor parte testável, o **método**.

Para realizar os testes de integração, é preciso que cada teste insira os dados necessários no banco de dados para checar o que se pretende validar. No final do teste, é importante que ele se conecte ao banco para remover os dados que foram usados.

### 4.3.3 Recursos Necessários
- Documentação detalhada dos requisitos.
- Critérios de aceitação bem definidos.
- Ferramentas e ambientes de teste configurados adequadamente.

## 4.4 Padrões para Execução de Testes <a id="testes3"></a>
### 4.4.1 Responsabilidade pela Execução
- **Testes Unitários**: Executados automaticamente por meio de pipelines de integração contínua (GitHub Actions) após uma Pull Request (PR)
- **Testes de Integração**: {Acrescentar a forma que irá fazer}.

### 4.4.2 Comportamento em Caso de Erros
- **Erros detectados**:
  - Enviar logs para facilitar a análise.
  - Testadores notificarão as equipes responsáveis pelos erros identificados nos testes de integração.

## 4.5 Processo de Testes <a id="testes4"></a>
### 4.5.1 Correção de Erros nos Testes de Integração
A correção dos erros identificados nos testes de integração ficará a cargo de um responsável específico em cada área (frontend e backend), que será notificado pelos testadores sempre que um problema for encontrado.
### 4.5.2 Acompanhamento e Correções
- Falhas devem ser documentadas como issues no Taiga para rastreamento e priorização.
- **Detalhes da Issue**:
  - Critérios de aceitação da tarefa em que o teste falhou.
  - Logs de execução do teste para facilitar a análise.
Após as correções, os testes devem ser reexecutados para garantir que o problema foi resolvido sem introduzir novos erros.

## 4.6 Estrutura do ambiente de Teste <a id="testes5"></a>
Os testes serão organizados com uma estrutura clara e ferramentas específicas para o backend e frontend.
### 4.6.1 Backend
#### Biblioteca Utilizada
- **Junit**: Framework para criação e execução dos testes.

#### Exemplo de Estrutura:

```
```

### 4.6.2 Frontend
#### Biblioteca Utilizada
- **Vitest**: Framework para criação e execução dos testes.

#### Exemplo de Estrutura:

```
```