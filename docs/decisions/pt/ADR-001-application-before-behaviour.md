# ADR-001 — Application Risk Antes de Behaviour Risk

**Status:** Aceito  
**Tipo de Decisão:** Arquitetura Analítica  
**Escopo:** Ciclo de Vida do Risco de Crédito  
**Release:** R0 — Fundação de Domínio e Semântica  
**Data:** 2026-08-13

---

## 1. Contexto

A Credit Risk Intelligence Platform foi projetada como uma capacidade
evolutiva de inteligência de decisão, e não como um modelo isolado
de machine learning.

O risco de crédito pode ser avaliado em diferentes momentos do ciclo
de vida do cliente e do crédito.

Dois grandes problemas analíticos são relevantes para este projeto:

### Application Risk

Risco avaliado no momento ou antes da decisão de crédito.

A pergunta fundamental é:

> Dadas as informações disponíveis no momento da solicitação,
> qual é o risco de crédito futuro esperado do solicitante?

A unidade analítica inicialmente é:

> uma linha = uma solicitação de crédito

O conjunto de informações pode incluir:

- perfil do solicitante;
- informações de renda e emprego;
- características do crédito solicitado;
- informações do domicílio;
- informações externas de bureau disponíveis no momento da solicitação;
- relacionamentos históricos conhecidos antes da decisão.

### Behaviour Risk

Risco avaliado após uma relação de crédito já ter sido estabelecida.

A pergunta fundamental passa a ser:

> Dado o comportamento observado do cliente até um ponto definido no tempo,
> qual é a probabilidade de deterioração futura do crédito ou default?

A unidade analítica torna-se temporal, como:

> cliente × data de observação

ou:

> conta × mês de observação

Behaviour Risk, portanto, introduz conceitos adicionais como:

- janela de observação;
- janela de performance;
- Months on Book (MOB);
- comportamento de pagamento;
- saldos;
- utilização de crédito;
- estados de inadimplência;
- roll rates;
- tendências temporais;
- censura;
- sinais de alerta antecipado.

Esses são problemas relacionados de risco de crédito, mas não são o mesmo
problema analítico.

---

## 2. Problema

Construir Application Risk e Behaviour Risk simultaneamente criaria
ambiguidade em:

- momento de observação;
- granularidade analítica;
- disponibilidade das features;
- definição do target;
- horizonte de previsão;
- validação temporal;
- controles de leakage;
- política de decisão;
- interpretação das saídas dos modelos.

Também poderia fazer com que informações históricas ou pós-originação fossem
utilizadas sem determinar explicitamente se estariam disponíveis no ponto
de decisão.

Isso enfraqueceria tanto a validade analítica quanto a clareza arquitetural.

---

## 3. Decisão

A Credit Risk Intelligence Platform desenvolverá **Application Risk
antes de Behaviour Risk**.

A evolução do projeto seguirá:

### R0 — Fundação de Domínio e Semântica

Definir:

- ciclo de vida do crédito;
- contexto de decisão;
- vocabulário controlado;
- ontologia de domínio;
- limites temporais;
- granularidade analítica;
- semântica do outcome;
- métricas;
- regras de negócio;
- famílias semânticas de features;
- guardrails analíticos.

### R1 — Application Risk Core

Desenvolver uma capacidade de Application Risk utilizando informações
disponíveis no momento da solicitação.

Fontes primárias iniciais:

- `application_train`
- `application_test`

### R2 — Application Risk 360

Enriquecer a capacidade de Application Risk com informações históricas
que possam ser demonstradas como disponíveis antes ou no momento da
decisão da solicitação.

Fontes candidatas incluem:

- histórico de bureau;
- solicitações anteriores;
- relacionamentos de crédito anteriores;
- comportamento de pagamento anterior;
- saldos históricos.

Informações históricas comportamentais **não transformam automaticamente
o modelo em um Behaviour Score**.

Se a informação for conhecida no ponto de observação da nova solicitação,
ela permanece parte de um conjunto enriquecido de informações de
Application Risk.

### R3 — External Risk Intelligence

Avaliar informações externas adicionais e medir seu valor incremental
para a decisão da solicitação.

### R4 — Behavioural Risk

Somente nesta release a plataforma fará explicitamente a transição para
modelagem longitudinal de risco.

Essa transição exige um novo contrato analítico temporal definindo:

- data de observação;
- janela de observação;
- janela de performance;
- horizonte de previsão;
- granularidade temporal cliente/conta;
- estados de inadimplência;
- censura;
- controles de leakage;
- estratégia de validação.

---

## 4. Princípio Temporal

A classificação de uma feature como válida para Application Risk dependerá
principalmente de **quando a informação estava disponível**, e não apenas
do dataset de onde se originou.

A regra orientadora é:

> Uma feature pode ser utilizada para Application Risk somente se sua
> informação estivesse disponível no ponto de observação da solicitação
> ou antes dele.

Portanto:

    tempo do evento da feature
            │
            ▼
    ────────────────┬────────────────────────────► tempo
                    │
             solicitação t0
                    │
          ┌─────────┴─────────┐
          │                   │
       antes de t0         depois de t0
          │                   │
          ▼                   ▼
    potencialmente          proibida
        válida            para scoring
                         de application

A disponibilidade ainda deve ser verificada individualmente, pois registros
históricos podem conter campos derivados ou informações futuras que não
seriam observáveis em `t0`.

---

## 5. Limite Analítico

Para Application Risk, o contrato analítico inicial é:

| Componente | Definição |
|---|---|
| Momento da decisão | Solicitação de crédito |
| Ponto de observação | `t0` |
| Granularidade analítica | Solicitação de crédito |
| Limite de informação | Informação observável em `t0` ou antes |
| Saída | Risco de crédito futuro estimado |
| Consumidor primário | Processo de decisão de crédito |
| Uso inicial | Avaliação de risco / scoring |
| Informação pós-`t0` | Proibida, salvo quando explicitamente parte da definição do outcome |

Para Behaviour Risk, um contrato separado será estabelecido posteriormente.

---

## 6. Consequência Ontológica

A ontologia deve preservar a distinção entre conceitos associados à decisão
no momento da solicitação e ao comportamento pós-originação.

Uma estrutura conceitual simplificada é:

    Customer
       │
       ├── SUBMITS ───────► CreditApplication
       │
       ├── HAS ───────────► CustomerProfile
       │
       └── HAS ───────────► KnownCreditHistory
                                  │
                                  ▼
                           ApplicationRisk
                                  │
                                  ▼
                           CreditDecision


    CreditAccount
       │
       ├── GENERATES ─────► PaymentEvent
       ├── HAS ───────────► BalanceSnapshot
       ├── ENTERS ────────► DelinquencyState
       │
       └── PRODUCES ──────► BehaviourRiskSignal

Application Risk e Behaviour Risk podem compartilhar entidades e informações
históricas, mas devem preservar semânticas de observação distintas.

---

## 7. Consequência para a Arquitetura de Dados

Os nomes dos datasets não determinarão o papel semântico da informação.

Em vez disso, cada família de features candidata deverá eventualmente
documentar:

- dataset de origem;
- campo de origem;
- significado de negócio;
- entidade;
- evento ou estado representado;
- granularidade analítica;
- tempo de referência;
- disponibilidade em `t0`;
- transformação;
- risco de leakage;
- uso analítico aprovado.

Essas informações contribuirão posteriormente para a linhagem semântica:

> Fonte → Campo → Conceito → Feature → Modelo → Saída de Risco → Decisão

---

## 8. Consequência para a Modelagem

R1 não tentará maximizar a performance preditiva utilizando todos os
datasets disponíveis do Home Credit.

Em vez disso, R1 estabelece um baseline controlado.

A progressão torna-se:

    Somente Application
          │
          ▼
    Application + histórico conhecido
          │
          ▼
    Application + inteligência externa
          │
          ▼
    Modelagem longitudinal de comportamento

Isso permite ao projeto medir o **valor incremental da informação** de cada
camada, em vez de misturar todas as informações disponíveis desde o início.

---

## 9. Consequência para a Avaliação

O projeto avaliará, posteriormente, mais do que a discriminação do modelo.

Cada release deverá permitir análise de:

- performance preditiva;
- calibração;
- KS / Gini;
- estabilidade;
- impacto na aprovação;
- impacto na bad rate;
- disponibilidade da informação;
- custo operacional;
- requisitos de governança;
- valor incremental da informação.

Isso apoia o objetivo mais amplo de Credit Risk Decision Intelligence.

---

## 10. Guardrails

Os seguintes guardrails são estabelecidos por este ADR.

### G-001 — Ponto de Observação

Todo dataset de modelagem deve possuir um ponto de observação explicitamente
definido.

### G-002 — Disponibilidade da Feature

Toda feature deve poder ser defendida como disponível no ponto de observação
relevante ou antes dele.

### G-003 — Sem Leakage Pós-Outcome

Informações geradas após o ponto de observação não podem ser utilizadas
como preditores quando revelarem informações futuras sobre o outcome.

### G-004 — Granularidade Analítica Explícita

Modelos de Application e Behaviour devem declarar sua granularidade analítica.

### G-005 — Dados Históricos Não Implicam Behaviour Score

Informações históricas comportamentais disponíveis no momento da solicitação
podem enriquecer Application Risk sem transformar o problema analítico em
Behaviour Risk.

### G-006 — Behaviour Exige um Novo Contrato Temporal

Behaviour Risk não pode começar até que janelas de observação, janelas de
performance, horizontes de previsão e validação temporal estejam explicitamente
definidos.

---

## 11. Alternativas Consideradas

### Alternativa A — Começar diretamente com Behaviour Risk

Rejeitada para as releases iniciais.

Behaviour Risk exige uma arquitetura temporal substancialmente mais complexa
e tornaria mais difícil estabelecer incrementalmente as fundações semânticas
e de decisão.

### Alternativa B — Combinar imediatamente todas as fontes do Home Credit

Rejeitada.

Embora isso pudesse melhorar a performance preditiva mais cedo, dificultaria
a medição do valor incremental da informação e aumentaria o risco de leakage
temporal e ambiguidade semântica.

### Alternativa C — Construir modelos de Application e Behaviour em paralelo

Rejeitada.

Os dois problemas exigem diferentes granularidades analíticas, contratos
temporais e estratégias de validação.

O desenvolvimento paralelo nesta etapa aumentaria desnecessariamente a
complexidade do projeto.

---

## 12. Consequências

### Positivas

- arquitetura temporal clara;
- menor risco de leakage;
- granularidade analítica explícita;
- evolução do projeto interpretável;
- valor incremental da informação mensurável;
- linhagem semântica mais limpa;
- governança facilitada;
- distinção mais forte entre problemas de scoring;
- fundação reutilizável para futuro Behaviour Risk.

### Trade-offs

- Behaviour Risk é deliberadamente adiado;
- releases iniciais podem utilizar menos informações disponíveis;
- documentação semântica adicional é necessária;
- a disponibilidade das features deve ser validada explicitamente.

Esses trade-offs são aceitos porque a validade analítica e a rastreabilidade
da decisão têm prioridade sobre complexidade prematura do modelo.

---

## 13. ADRs Relacionados

Esta decisão estabelece a fundação para:

- **ADR-002 — Application-Only Scope for Release 1**
- **ADR-003 — Default Outcome Definition**
- **ADR-004 — Feature Availability at t0**
- **ADR-005 — No Post-Outcome Leakage**

Esses ADRs operacionalizarão progressivamente os princípios aqui estabelecidos.

---

## 14. Princípio da Decisão

> Modelos de risco de crédito são definidos não apenas pelos dados que
> utilizam, mas pelo momento da decisão, pelo limite de observação e pelo
> outcome futuro que foram projetados para prever.

---

## 15. Status

**Aceito**

Este ADR torna-se parte do contrato arquitetural da Credit Risk Intelligence
Platform e aplica-se a todas as releases subsequentes, salvo se for substituído
por outro ADR aceito.
