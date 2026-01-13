# Automação de Governança de Master Data (Salesforce ↔ SAP)

**O Problema:** Divergências críticas entre as informações da cotação gerada no Salesforce e os dados reais do pedido (PO) do cliente, ocasionando erros de cadastro (Master Data) no SAP, bloqueios de faturamento e retrabalho manual .

## A Solução
Desenvolvimento de uma automação RPA utilizando **Power Automate** integrado ao **Microsoft Planner** para criar uma camada de validação (Quality Gate) antes da entrada do pedido. O fluxo monitora e intercepta pedidos críticos via e-mail, forçando a conferência de dados mestres antes do input no ERP .

---

## Funcionalidades da Automação

O robô executa as seguintes etapas no fluxo de trabalho:

### 1. Monitoramento e Gatilho
* Monitora continuamente a caixa de e-mail compartilhada de Order Entry .
* Ativa o fluxo automaticamente quando um novo pedido chega na caixa de entrada .

### 2. Filtragem Lógica Inteligente
* Analisa o assunto do e-mail em busca da palavra-chave "Instruments" .
* Utiliza expressões lógicas para garantir a leitura independente de formatação (Case Insensitive) .

### 3. Orquestração de Governança (Planner)
* Cria automaticamente um card no painel do Planner no bucket "Recepção Pedido" .
* Atribui a etiqueta de controle **"Conferir Master Data X PO Cliente"** .
* Define o responsável pela tarefa para garantir a conferência .

### 4. Sanitização de Dados
* Extrai o corpo do e-mail original .
* Aplica expressões Regex para remover tags HTML e formatações poluídas, inserindo apenas o texto limpo na descrição da tarefa .

---

## Stack Tecnológico

* **Ferramenta:** Microsoft Power Automate (Cloud Flow) .
* **Gestão de Tarefas:** Microsoft Planner .
* **Integração:** Office 365 Outlook, Salesforce (Origem), SAP (Destino) .

---

## Benefícios e Impacto

* **Integridade de Dados:** Garantia de redução de inconsistências entre Salesforce/SAP e dados do cliente .
* **Eficiência:** Menor necessidade de comunicação manual e eliminação de retrabalho .
* **Rastreabilidade:** Log auditável no Planner indicando quem conferiu o pedido e quando .
* **Alinhamento CRM x ERP:** Assegura que os ajustes de Master Data sejam feitos antes da finalização do pedido .

---

## Estrutura do Fluxo (Low-Code)

O fluxo foi desenhado utilizando ações e expressões do Power Automate:

1.  **Trigger (When a new email arrives):** Gatilho conectado à caixa compartilhada .
2.  **Condition (Check String):** Validação `toLower(Subject) contains 'instruments'` .
3.  **Action (Create Task):** Geração do card no Planner com checklist de validação .
4.  **Expression (Data Cleaning):** Uso de `replace()` com Regex para limpar o corpo do e-mail na descrição da tarefa .

---

**Status do Projeto:** Concluído 