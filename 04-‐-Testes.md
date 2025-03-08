## 4.1 Como e Quais Testes Serão Implementados no Projeto DashFlow
O projeto Dashflow vai usar dois tipos de testes: os testes unitários e os testes de integração. Este documento explica como vamos criar e realizar esses testes. Ele inclui informações sobre quem vai fazer cada parte, quando os testes devem ser feitos, quais ferramentas serão necessárias, como será o processo e as orientações para lidar com problemas, além de quem será responsável por resolver as falhas.

# Diretrizes para Implementação de Testes - Projeto Dashflow

## 4.3 Introdução
Este documento define as regras e orientações para os testes do projeto Dashflow, incluindo testes individuais e testes que combinam várias partes do sistema.

## 4.4 Padrões para Criação de Testes
### 4.4.1. Responsabilidade pela Criação
- **Desenvolvedores**: Responsáveis pelos testes unitários das funcionalidades que implementarem.
- **Testador**: Responsáveis pelos testes de integração, garantindo a validação das interações entre módulos.

### 4.4.2. Momento de Criação
- Os testes devem ser criados logo após a finalização do método/feature. Nos casos de testes unitários é importante testar a menor parte testável, o **método**.

Para realizar os testes de integração, é preciso que cada teste insira os dados necessários no banco de dados para checar o que se pretende validar. No final do teste, é importante que ele se conecte ao banco para remover os dados que foram usados.

### 4.4.3. Recursos Necessários
- Documentação detalhada dos requisitos.
- Critérios de aceitação bem definidos.
- Ferramentas e ambientes de teste configurados adequadamente.

## 4.5. Padrões para Execução de Testes
### 4.5.1. Responsabilidade pela Execução
- **Testes Unitários**: Executados automaticamente por meio de pipelines de integração contínua (GitHub Actions) após uma Pull Request (PR)
- **Testes de Integração**: {Acrescentar a forma que irá fazer}.
