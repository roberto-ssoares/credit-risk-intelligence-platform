# ADR-003 — Definição do Outcome de Risco de Crédito

**Status:** Aceito com Limitação da Fonte  
**Tipo de Decisão:** Semântica do Outcome  
**Escopo:** R1 — Application Risk Core  
**Release:** R0 — Fundação de Domínio e Semântica  
**Data:** 2026-08-13

---

## 1. Contexto

A Credit Risk Intelligence Platform exige uma definição explícita do outcome
previsto pelo modelo de Application Risk.

R1 utiliza os datasets de application do Home Credit:

- `application_train`
- `application_test`

O dataset de treinamento contém o campo binário `TARGET`.

O dicionário de dados da fonte disponível define `TARGET` como:

> 1 — cliente com dificuldades de pagamento: o cliente apresentou atraso
> superior a X dias em pelo menos uma das primeiras Y parcelas do empréstimo
> na amostra.

Todos os demais casos são representados por `TARGET = 0`.

A documentação da fonte disponível para este projeto não especifica os valores
numéricos representados por X e Y.

Portanto, o dataset fornece um rótulo operacional para dificuldade de pagamento,
mas a documentação disponível não permite reconstruir um limiar preciso de
inadimplência ou horizonte de performance.

---

## 2. Problema

A terminologia de risco de crédito deve distinguir conceitos como:

- dificuldade de pagamento;
- inadimplência;
- default;
- mau pagador;
- probabilidade de default;
- default regulatório.

Esses conceitos estão relacionados, mas não são semanticamente intercambiáveis.

Se `TARGET = 1` fosse automaticamente renomeado como `default`, o projeto
afirmaria implicitamente informações não suportadas pela documentação da fonte.

Por exemplo, atualmente o projeto não consegue estabelecer, a partir da fonte
disponível:

- o limiar exato de days past due;
- o número exato de parcelas observadas;
- uma definição convencional de 30+, 60+ ou 90+ DPD;
- um horizonte de performance de 12 meses;
- uma definição regulatória de default;
- regras de cura;
- critérios de write-off;
- critérios de reestruturação.

Tais suposições criariam falsa precisão semântica.

---

## 3. Decisão

Para R1, o outcome canônico da fonte será representado como:

`PaymentDifficultyOutcome`

O campo físico da fonte permanece:

`TARGET`

O mapeamento semântico canônico é:

    application_train.TARGET
              │
              ▼
    PaymentDifficultyOutcome
              │
              ├── 0 = sem dificuldade de pagamento de acordo
              │        com a definição da fonte
              │
              └── 1 = dificuldade de pagamento de acordo
                       com a definição da fonte

O projeto modelará:

> Probabilidade do outcome de dificuldade de pagamento definido pela fonte.

Até que uma definição mais precisa e autoritativa do outcome esteja disponível,
o projeto não afirmará que `TARGET = 1` equivale a uma definição regulatória
ou específica de uma instituição para default.

---

## 4. Definição da Fonte

### Campo físico

`TARGET`

### Tabela de origem

`application_train`

### Tipo

Outcome binário.

### Classe positiva

`TARGET = 1`

### Significado na fonte

Cliente com dificuldades de pagamento.

### Descrição operacional disponível

O cliente apresentou atraso superior a X dias em pelo menos uma das primeiras
Y parcelas do empréstimo.

### Classe negativa

`TARGET = 0`

Todos os demais casos segundo a definição da fonte.

---

## 5. Limitação Semântica Conhecida

Os valores representados por:

- X dias;
- Y parcelas;

não estão especificados na documentação da fonte atualmente disponível para
o projeto.

Portanto:

    Conhecido
      │
      ├── target binário
      ├── dificuldade de pagamento
      ├── condição de atraso no pagamento
      └── observação nas parcelas iniciais
                │
                ▼
             TARGET
                │
                ▼
    Desconhecido na documentação disponível
      │
      ├── limiar DPD exato
      ├── horizonte exato em parcelas
      ├── horizonte de calendário exato
      ├── lógica de cura
      └── equivalência com default regulatório

Essa limitação deve permanecer visível durante todo R1.

---

## 6. Vocabulário Controlado

A seguinte terminologia é estabelecida.

### Payment Difficulty

Termo canônico para o outcome observado da fonte representado por `TARGET`.

### Positive Outcome

Um registro onde:

`TARGET = 1`

### Negative Outcome

Um registro onde:

`TARGET = 0`

### Credit Risk

Conceito mais amplo do domínio que descreve a incerteza relacionada à
performance futura de pagamento.

### Default

Conceito de risco de crédito no nível de domínio.

Não deve ser tratado como exatamente equivalente a `TARGET = 1`, salvo se uma
definição explícita de negócio estabelecer essa equivalência.

### Probability of Payment Difficulty

Probabilidade estimada pelo modelo associada ao target definido pela fonte.

### Probability of Default — PD

Termo reservado.

R1 não deve rotular automaticamente sua saída como PD regulatória ou
institucional apenas porque prevê `TARGET`.

---

## 7. Semântica da Saída do Modelo

A saída probabilística direta do modelo em R1 será, portanto, interpretada como:

`P(PaymentDifficultyOutcome = 1 | informação disponível em t0)`

Conceitualmente:

    Informação da application em t0
                │
                ▼
           Modelo de Risco
                │
                ▼
    Probability of Payment Difficulty
                │
                ▼
          Ranking de Risco
                │
                ▼
           Bandas de Risco
                │
                ▼
        Simulação de Decisão

Isso preserva a semântica efetivamente suportada pela fonte.

---

## 8. Relação com Application Risk

ADR-001 estabeleceu que o primeiro problema analítico é Application Risk.

ADR-002 estabeleceu que R1 utiliza somente os datasets de application.

ADR-003 agora estabelece o que R1 tenta prever.

Em conjunto:

    Momento da decisão
        Application
            │
            ▼
    Ponto de observação
            t0
            │
            ▼
    Conjunto de informação
      Application-only
            │
            ▼
         Modelo
            │
            ▼
    Payment Difficulty
         Outcome
            │
            ▼
       Ranking de Risco
            │
            ▼
       Suporte à Decisão

Isso se torna o contrato analítico inicial de R1.

---

## 9. Ontologia do Outcome

A ontologia deve distinguir o label observado no dataset de conceitos mais
amplos de risco de crédito.

Uma representação preliminar é:

    CreditApplication
           │
           ├── HAS_OBSERVATION_POINT ──► ApplicationTime
           │
           │
           └── HAS_OUTCOME ────────────► PaymentDifficultyOutcome
                                              │
                                              ├── NegativeOutcome
                                              │
                                              └── PositiveOutcome

    PaymentDifficultyOutcome
           │
           └── IS_RISK_SIGNAL_FOR ─────► CreditRisk

    Default
           │
           └── IS_A ───────────────────► CreditRiskOutcome

`PaymentDifficultyOutcome` e `Default` permanecem, portanto, conceitos
distintos, salvo se um mapeamento explícito for posteriormente justificado.

---

## 10. Mapeamento Físico-Semântico

A camada semântica deverá eventualmente conter um mapeamento semelhante a:

    source:
      dataset: application_train
      field: TARGET

    semantic_object:
      name: PaymentDifficultyOutcome
      type: outcome

    values:
      0: negative
      1: positive

    observation_context:
      moment: post-application loan performance

    source_definition:
      condition:
        late_payment_days: X
        installment_horizon: Y

    documentation_status:
      late_payment_days: unspecified
      installment_horizon: unspecified

    semantic_status:
      source_defined: true
      regulatory_default_equivalent: false
      limitation_documented: true

Esse mapeamento será posteriormente representado em artefatos governados
de ontologia.

---

## 11. Guardrails

### G-007 — Sem Equivalência de Default Não Suportada

`TARGET = 1` não deve ser apresentado como equivalente a uma definição
regulatória de default sem evidência de suporte.

### G-008 — Preservar a Semântica da Fonte

O significado original "payment difficulties" deve permanecer rastreável
desde o campo físico até a saída do modelo e a interpretação de negócio.

### G-009 — X e Y Desconhecidos Devem Permanecer Desconhecidos

O projeto não deve inferir ou inventar os valores de X ou Y.

### G-010 — Terminologia PD Exige Qualificação

Se o termo "Probability of Default" for utilizado para fins educacionais ou
comparativos, a documentação deve declarar que o modelo efetivamente prevê
o outcome de dificuldade de pagamento definido pela fonte.

A terminologia preferida em R1 é:

`Probability of Payment Difficulty`

### G-011 — A Definição do Outcome É Versionada

Qualquer refinamento futuro da semântica do target exige mudança explícita
de versão e revisão arquitetural.

---

## 12. Consequência para a Avaliação

As métricas de avaliação permanecem válidas para o target binário.

R1 pode avaliar:

- ROC-AUC;
- Gini;
- KS;
- Precision;
- Recall;
- F1;
- calibração;
- rank ordering;
- análise por decis;
- separação das bandas de risco.

Entretanto, essas métricas medem a capacidade do modelo de prever e ordenar
o `TARGET` definido pela fonte.

Elas não devem ser interpretadas como validação contra uma definição diferente
de default.

---

## 13. Consequência para a Interpretação de Negócio

A comunicação de negócio deve preferir linguagem como:

> O modelo estima a probabilidade relativa de dificuldade de pagamento
> segundo a definição de outcome fornecida pelo dataset de origem.

Evitar:

> O modelo estima a probabilidade regulatória de default.

Também evitar:

> TARGET = 1 significa 90+ DPD.

salvo se documentação autoritativa futura estabelecer essas definições.

---

## 14. Consequência para a Política de Decisão

R1 pode simular decisões de crédito utilizando a saída do modelo.

Por exemplo:

    Menor risco estimado
            │
            ▼
       banda de menor risco

    Risco estimado intermediário
            │
            ▼
       banda de revisão

    Maior risco estimado
            │
            ▼
       banda de maior risco

Estas são simulações analíticas.

Não são políticas de crédito de produção e não devem ser apresentadas como
cutoffs regulatórios.

---

## 15. Refinamento Futuro

Uma versão futura poderá substituir ou enriquecer esta definição do outcome
caso o projeto obtenha informação autoritativa especificando:

- limiar exato de inadimplência;
- horizonte exato de performance;
- definição de default;
- regras de write-off;
- regras de cura;
- regras de reestruturação;
- critérios regulatórios.

Tal refinamento deverá produzir uma nova versão semântica do outcome.

Exemplo:

    PaymentDifficultyOutcome v1
                 │
                 ▼
       mapeamento autoritativo
                 │
                 ▼
    InstitutionalDefaultOutcome v2

A definição original da fonte deve permanecer preservada para fins de linhagem.

---

## 16. Alternativas Consideradas

### Alternativa A — Renomear TARGET diretamente para Default

Rejeitada.

A documentação disponível da fonte não estabelece equivalência exata.

### Alternativa B — Assumir uma definição convencional de 90+ DPD

Rejeitada.

Não existe evidência de suporte na documentação da fonte atualmente disponível.

### Alternativa C — Manter apenas o nome físico TARGET

Rejeitada.

Embora tecnicamente seguro, isso deixaria a semântica de negócio escondida
dentro de um nome de campo específico do dataset.

### Alternativa D — Utilizar PaymentDifficultyOutcome como conceito canônico

Aceita.

Isso preserva o significado da fonte e evita afirmações semânticas não suportadas.

---

## 17. Consequências

### Positivas

- evita falsa precisão semântica;
- preserva a linhagem da fonte;
- separa labels de dataset de conceitos de domínio;
- melhora a qualidade da ontologia;
- suporta futuro alinhamento regulatório;
- torna a comunicação do modelo mais defensável;
- fortalece a governança de risco de modelo.

### Trade-offs

- a terminologia é menos familiar do que o termo genérico "default";
- parte da linguagem convencional de credit scoring deve ser qualificada;
- a documentação torna-se mais explícita;
- futuros datasets de negócio podem exigir remapeamento do outcome.

Esses trade-offs são aceitos.

A precisão semântica tem prioridade sobre terminologia conveniente.

---

## 18. ADRs Relacionados

Depende de:

- ADR-001 — Application Risk Before Behaviour Risk
- ADR-002 — Application-Only Scope for Release 1

Prepara:

- ADR-004 — Feature Availability at t0
- ADR-005 — No Post-Outcome Leakage

Alimenta:

- vocabulário controlado;
- ontologia de risco de crédito;
- catálogo de métricas;
- linhagem semântica;
- Notebook 00;
- documentação do modelo R1.

---

## 19. Princípio da Decisão

> Um modelo prevê o outcome que os dados realmente definem — não o outcome
> que gostaríamos que o nome da variável representasse.

---

## 20. Status

**Aceito com Limitação da Fonte**

O outcome canônico de R1 é `PaymentDifficultyOutcome`.

`TARGET = 1` representa o outcome positivo de dificuldade de pagamento
definido pela fonte.

Os valores exatos de X dias e Y parcelas permanecem explicitamente desconhecidos
na documentação atualmente disponível para o projeto.
