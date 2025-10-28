# 🚀 DIO - Laboratório de AWS Step Functions

Repositório criado para o desafio de projeto "Consolidando Workflows Automatizados com AWS Step Functions" da plataforma DIO.me.

## 🎯 Objetivo do Projeto

O objetivo deste laboratório foi aplicar os conhecimentos adquiridos sobre o **AWS Step Functions** para orquestrar um workflow automatizado. O foco foi entender como criar, gerenciar e monitorar máquinas de estado para coordenar múltiplos serviços da AWS.

---

## 💡 Conceitos Principais Abordados

Durante as aulas e a execução do laboratório, os seguintes conceitos foram explorados:

### 1. O que é AWS Step Functions?
Baseado em minhas anotações das aulas, o AWS Step Functions é fundamentalmente um serviço de **orquestração de serviços**.

* É um serviço que facilita a **coordenação de aplicativos e microserviços**.
* Funciona como um **construtor visual** para modelar e criar **fluxos de trabalho (workflows)**.
* O objetivo desses workflows é **permitir a integração e automação de múltiplos serviços da AWS** em uma sequência lógica.

### 2. Principais Tipos de Estado
* **`Task`**: (O que faz? Representa uma unidade de trabalho, como invocar um Lambda.)
* **`Choice`**: (O que faz? Adiciona lógica de ramificação (if/then/else) ao workflow.)
* **`Parallel`**: (O que faz? Permite executar ramificações paralelas do workflow.)
* **`Map`**: (O que faz? Usado para processar itens em uma coleção/array dinamicamente.)
* **`Pass`**: (O que faz? Simplesmente passa a entrada para a saída, útil para debug ou transformar dados.)

---

### Exemplo de arquitetura de um Workflow

```mermaid
graph TD
    Start[Início] --> ValidateStock(Validar Estoque - Lambda)
    ValidateStock --> StockChoice{Estoque OK?}
    StockChoice -- Sim --> ProcessPayment(Processar Pagamento - Lambda)
    ProcessPayment --> Success[Pedido Concluído]
    StockChoice -- Não --> NotifyFailure(Notificar Falha - SNS)
    NotifyFailure --> Failure[Pedido Falhou]
