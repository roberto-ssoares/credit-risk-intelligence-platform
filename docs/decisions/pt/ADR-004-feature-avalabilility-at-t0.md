# ADR-004 — Disponibilidade de Features em t0

**Status:** Aceito  
**Tipo de Decisão:** Governança Temporal e de Features  
**Escopo:** R1 — Application Risk Core  
**Release:** R0 — Fundação de Domínio e Semântica  
**Data:** 2026-08-13

---

## 1. Contexto

A Credit Risk Intelligence Platform desenvolve R1 como uma capacidade de
Application Risk.

ADR-001 estabeleceu que Application Risk precede Behaviour Risk.

ADR-002 restringiu R1 aos datasets de application:

- `application_train`
- `application_test`

ADR-003 estabeleceu como outcome canônico de modelagem:

`PaymentDifficultyOutcome`

O próximo requisito é definir quais preditores candidatos são legítimos no
ponto de observação da application.

O ponto de observação orientador é:

`t0 = contexto da decisão da application`

O fato de um campo estar fisicamente presente em uma fonte de dados aprovada
não implica automaticamente que ele seja válido para desenvolvimento do modelo.

A elegibilidade da feature depende das informações que estariam disponíveis
quando a decisão de risco fosse tomada.

---

## 2. Problema

Datasets preditivos frequentemente contêm variáveis cuja semântica temporal é
menos óbvia do que sua localização física sugere.

Um campo pode:

- existir em uma tabela de application;
- descrever informação histórica;
- conter um valor derivado;
- resumir informações de outro processo;
- ter sido atualizado após o evento original;
- codificar indiretamente informação futura.

Portanto, esta regra é insuficiente:

> O campo existe em `application_train`, portanto pode ser utilizado.

A pergunta correta é:

> Esta informação poderia razoavelmente ser conhecida pelo sistema de decisão
> em t0 ou antes?

Sem essa distinção, o projeto corre risco de:

- leakage temporal;
- performance irrealista do modelo;
- comportamento em produção não reprodutível;
- ambiguidade semântica;
- simulações de decisão inválidas.

---

## 3. Decisão

Todo preditor candidato em R1 deve receber uma classificação explícita de
disponibilidade temporal antes de tornar-se uma feature aprovada.

A classificação canônica é:

- `AVAILABLE_AT_T0`
- `HISTORICAL_AVAILABLE_AT_T0`
- `DERIVED_FROM_T0_INFORMATION`
- `UNKNOWN_AVAILABILITY`
- `POST_T0`
- `OUTCOME_RELATED`

Somente as três primeiras classes são elegíveis para modelagem por padrão.

As demais exigem exclusão ou resolução explícita.

---

## 4. Ponto de Observação

Para R1:

`ObservationPoint = ApplicationTime`

Conceitualmente:

    passado histórico
          │
          │
          ▼
    ──────────────── t0 ───────────────────────► futuro
                     │
                     │
              decisão da application
                     │
           ┌─────────┴─────────┐
           │                   │
      informação          informação
      conhecida até t0     após t0
           │                   │
           ▼                   ▼
       feature             preditor
       candidata           proibido

O vetor de features deve representar o estado da informação disponível nesse
limite de observação.

---

## 5. Classes de Disponibilidade

### 5.1 AVAILABLE_AT_T0

Informação diretamente observável como parte do processo de application.

Exemplos podem incluir:

- renda declarada;
- status de emprego;
- características do domicílio;
- valor do crédito solicitado;
- características da application.

Status:

`elegível`

### 5.2 HISTORICAL_AVAILABLE_AT_T0

Informação que descreve eventos anteriores a t0 e que poderia ter sido
recuperada ou conhecida no momento da application.

Exemplos podem incluir:

- histórico de crédito anterior;
- informações históricas de bureau;
- comportamento anterior de pagamento.

Para R1, informação histórica é elegível somente quando estiver fisicamente
presente nos datasets de application aprovados.

Datasets históricos adicionais permanecem adiados para R2 conforme ADR-002.

Status:

`potencialmente elegível`

A disponibilidade temporal ainda deve ser verificada.

### 5.3 DERIVED_FROM_T0_INFORMATION

Features calculadas exclusivamente a partir de informações já disponíveis em
t0 ou antes.

Exemplo:

    AMT_CREDIT
        +
    AMT_INCOME_TOTAL
        │
        ▼
    credit_to_income_ratio

Se ambos os campos de origem forem válidos em t0, a feature derivada também
poderá ser válida em t0.

Status:

`elegível se a linhagem for válida`

### 5.4 UNKNOWN_AVAILABILITY

O projeto não consegue estabelecer quando a informação se tornou disponível.

Status:

`em quarentena`

Esses campos não devem entrar no modelo R1 certificado até que sua semântica
temporal seja resolvida.

Disponibilidade desconhecida não equivale a disponível.

### 5.5 POST_T0

Informação gerada após o ponto de observação da application.

Status:

`proibido`

Exemplos conceituais incluem:

- pagamentos futuros;
- inadimplência futura;
- saldos futuros;
- atividade futura de cobrança;
- performance futura da conta.

### 5.6 OUTCOME_RELATED

Informação que revela direta ou indiretamente o outcome de modelagem.

Status:

`proibido`

`TARGET` é o exemplo óbvio no desenvolvimento supervisionado do modelo.

Campos derivados do outcome nunca devem entrar no conjunto de preditores.

---

## 6. Contrato Temporal da Feature

Toda feature candidata deverá eventualmente ser representada por um contrato
contendo pelo menos:

| Atributo | Significado |
|---|---|
| `feature_name` | Nome analítico da feature |
| `source_dataset` | Fonte física |
| `source_field` | Campo original |
| `business_concept` | Significado semântico |
| `entity` | Entidade representada |
| `reference_time` | Tempo representado pelo campo |
| `availability_class` | Classificação temporal |
| `available_at_t0` | Sim / Não / Desconhecido |
| `derivation` | Transformação utilizada |
| `source_features` | Entradas utilizadas pela feature derivada |
| `leakage_risk` | Baixo / Médio / Alto |
| `r1_status` | Candidata / Aprovada / Quarentena / Rejeitada |
| `decision_reason` | Motivo da classificação |

Esse contrato torna-se parte da governança de features.

---

## 7. Pipeline de Aprovação de Features

As colunas físicas devem passar pelo seguinte processo:

    Dataset de Origem
          │
          ▼
      Campo de Origem
          │
          ▼
    Significado de Negócio
          │
          ▼
     Tempo de Referência
          │
          ▼
    Disponibilidade em t0
          │
          ▼
      Revisão de Leakage
          │
          ▼
    Feature Semântica
          │
          ▼
      Aprovação R1

Portanto:

`presença física != elegibilidade analítica`

---

## 8. Features Derivadas

Features derivadas herdam a restrição temporal mais rigorosa de suas entradas.

Para uma feature derivada:

`F = f(X1, X2, ..., Xn)`

a feature é válida em t0 somente se todas as entradas necessárias forem válidas
em t0.

Formalmente:

`available(F, t0) = AND(available(X1,t0), ..., available(Xn,t0))`

Se uma entrada tiver disponibilidade desconhecida:

`availability(F) = UNKNOWN_AVAILABILITY`

Se uma entrada for pós-t0:

`availability(F) = POST_T0`

Essa regra impede que feature engineering "lave" informação temporalmente
inválida, transformando-a em preditores aparentemente legítimos.

---

## 9. Features de Missingness

A ausência de informação pode, por si só, conter informação preditiva.

Por exemplo:

`FLAG_EXT_SOURCE_1_MISSING`

pode ser construída se a variável original estiver disponível dentro do processo
de informação de t0.

Entretanto, indicadores de missingness herdam o mesmo limite temporal de suas
variáveis de origem.

O projeto deve distinguir:

- informação genuinamente indisponível no momento da application;
- missingness do sistema/processo;
- informação estruturalmente não aplicável;
- valores perdidos durante processamento downstream.

Essas condições não são semanticamente equivalentes.

---

## 10. Scores Externos

Campos que representam scores externos de risco exigem atenção particular.

Um score pode existir fisicamente no dataset de application enquanto seu:

- provedor;
- data de cálculo;
- política de atualização;
- dados de entrada;
- latência de disponibilidade;

não estiverem totalmente documentados.

Portanto, scores externos podem inicialmente receber:

`AVAILABLE_AT_T0`

somente quando seu papel como informação disponível no momento da application
estiver suficientemente suportado.

Caso contrário:

`UNKNOWN_AVAILABILITY`

deve ser utilizado.

Importância preditiva não pode se sobrepor à incerteza temporal.

---

## 11. Variáveis Derivadas de Tempo

Variáveis que representam idade, duração do emprego, tempo de registro ou
conceitos temporais semelhantes exigem normalização semântica.

Uma representação física como:

`DAYS_BIRTH`

pode posteriormente gerar:

`age_years_at_application`

A feature semântica deve ancorar explicitamente seu tempo de referência:

`age at t0`

Da mesma forma:

`DAYS_EMPLOYED`

pode representar:

`employment tenure at t0`

A transformação deve preservar o significado temporal original.

---

## 12. Feature Registry

R1 manterá um registro governado de features.

Um schema preliminar é:

    feature_id
    feature_name
    semantic_family
    source_dataset
    source_field
    business_definition
    entity
    reference_time
    availability_class
    available_at_t0
    transformation
    leakage_risk
    r1_status
    rationale
    reviewed_by
    review_date
    version

Exemplo:

    feature_name:
      credit_to_income_ratio

    semantic_family:
      affordability

    source_dataset:
      application_train

    source_fields:
      - AMT_CREDIT
      - AMT_INCOME_TOTAL

    reference_time:
      application_t0

    availability_class:
      DERIVED_FROM_T0_INFORMATION

    available_at_t0:
      true

    leakage_risk:
      low

    r1_status:
      candidate

Esse registro posteriormente suportará a linhagem semântica.

---

## 13. Linhagem Semântica

A disponibilidade temporal torna-se parte da linhagem mais ampla:

    Fonte Física
          │
          ▼
      Campo de Origem
          │
          ▼
    Conceito de Negócio
          │
          ▼
     Tempo de Referência
          │
          ▼
    Feature Semântica
          │
          ▼
        Modelo
          │
          ▼
    Estimativa de Risco
          │
          ▼
       Decisão

Uma predição deve, portanto, ser rastreável não apenas até um campo, mas também
até a justificativa temporal para o uso desse campo.

---

## 14. Consequência Ontológica

A ontologia deve representar o tempo como parte do significado da feature.

Conceitualmente:

    CreditApplication
           │
           └── OCCURS_AT ─────────────► ApplicationTime

    ApplicantInformation
           │
           └── AVAILABLE_AT ──────────► ApplicationTime

    HistoricalCreditInformation
           │
           ├── DESCRIBES ─────────────► PastCreditEvent
           │
           └── KNOWN_AT ──────────────► ApplicationTime

    PaymentDifficultyOutcome
           │
           └── OBSERVED_AFTER ────────► ApplicationTime

Isso transforma a validade temporal em parte do modelo semântico, em vez de
uma convenção informal de modelagem.

---

## 15. Semântica Desconhecida

Quando a documentação for insuficiente, o projeto preservará a incerteza.

O seguinte padrão é explicitamente proibido:

    documentação ausente
            │
            ▼
       suposição
            │
            ▼
      feature aprovada

O padrão obrigatório é:

    documentação ausente
            │
            ▼
    UNKNOWN_AVAILABILITY
            │
            ▼
       quarentena
            │
            ▼
    investigar / documentar
            │
            ▼
       aprovar ou rejeitar

Isso segue a mesma disciplina semântica estabelecida para os parâmetros X e Y
desconhecidos no ADR-003.

---

## 16. Consistência Train/Test

Uma feature aprovada semelhante à produção também deve ser reproduzível no
dataset de inferência.

Portanto, a aprovação de uma feature em R1 exige verificar:

- disponibilidade do campo em treinamento;
- disponibilidade do campo em test/inferência;
- significado semântico compatível;
- transformação compatível;
- datatype compatível;
- tratamento de missingness compatível.

Uma feature disponível somente durante o desenvolvimento do modelo não é
automaticamente implantável.

---

## 17. Guardrails

### G-012 — Presença no Dataset Não É Aprovação da Feature

Um campo não é aprovado apenas porque existe em um dataset aprovado.

### G-013 — Disponibilidade Desconhecida Significa Quarentena

Campos com semântica temporal não resolvida não podem entrar no conjunto
certificado de features de R1.

### G-014 — Features Derivadas Herdam Restrições Temporais

Uma transformação não pode tornar temporalmente válida uma fonte inválida.

### G-015 — Feature Importance Não Pode se Sobrepor aos Controles de Leakage

Alto poder preditivo nunca é justificativa suficiente para utilizar uma feature
temporalmente inválida.

### G-016 — t0 Deve Ser Explícito

Toda feature R1 certificada deve ser interpretável em relação ao ponto de
observação da application.

### G-017 — Reprodutibilidade em Produção

Features utilizadas pelo modelo certificado devem ser reproduzíveis dentro do
limite de informação da inferência.

### G-018 — Decisões Temporais São Versionadas

Mudanças nas classificações de disponibilidade das features devem ser
documentadas e versionadas.

---

## 18. Estratégia de Validação

Antes da modelagem, o projeto deve produzir uma matriz de disponibilidade como:

| Feature | Família Semântica | Disponível em t0 | Risco de Leakage | Status R1 |
|---|---|---:|---|---|
| `AMT_INCOME_TOTAL` | affordability | Sim | Baixo | Candidata |
| `AMT_CREDIT` | requested credit | Sim | Baixo | Candidata |
| derived affordability ratio | affordability | Sim | Baixo | Candidata |
| `TARGET` | outcome | Não | Certo | Rejeitada |
| unresolved field | unknown | Desconhecido | Desconhecido | Quarentena |

Essa matriz torna-se evidência para o stage gate de R1.

---

## 19. Consequência para o Release Gate

R1 não pode entrar no desenvolvimento certificado do modelo até que:

- as features candidatas sejam inventariadas;
- famílias semânticas sejam atribuídas;
- tempos de referência sejam documentados;
- classes de disponibilidade sejam atribuídas;
- campos relacionados ao outcome sejam removidos;
- campos desconhecidos sejam colocados em quarentena;
- a linhagem das features derivadas seja estabelecida;
- a revisão de leakage seja concluída.

O artefato resultante torna-se:

`R1 Feature Availability Contract`

---

## 20. Alternativas Consideradas

### Alternativa A — Confiar em todos os campos de application_train

Rejeitada.

Pertencer fisicamente à tabela não comprova validade temporal.

### Alternativa B — Detectar leakage apenas por performance suspeita do modelo

Rejeitada.

Leakage é um problema de governança de dados e deve ser investigado antes da
avaliação do modelo.

### Alternativa C — Permitir campos desconhecidos até surgir evidência de leakage

Rejeitada.

Isso inverte o ônus da prova.

O projeto exige justificativa positiva para a elegibilidade da feature.

### Alternativa D — Contrato temporal explícito de features

Aceita.

Isso fornece a combinação mais forte de validade analítica, rastreabilidade e
reprodutibilidade futura em produção.

---

## 21. Consequências

### Positivas

- prevenção de leakage mais forte;
- governança explícita de features;
- limite de inferência reproduzível;
- melhor linhagem semântica;
- feature engineering mais clara;
- documentação de risco de modelo mais forte;
- melhor preparação para R2;
- decisões de modelagem auditáveis.

### Trade-offs

- documentação adicional;
- algumas variáveis potencialmente úteis podem inicialmente ficar em quarentena;
- feature engineering torna-se mais deliberada;
- a modelagem começa mais tarde.

Esses trade-offs são aceitos.

A performance preditiva deve ser alcançada dentro de um limite válido de
informação.

---

## 22. ADRs Relacionados

Depende de:

- ADR-001 — Application Risk Before Behaviour Risk
- ADR-002 — Application-Only Scope for Release 1
- ADR-003 — Credit Risk Outcome Definition

Prepara:

- ADR-005 — No Post-Outcome Leakage

Alimenta:

- `domain_vocabulary.yaml`
- `credit_risk_ontology.yaml`
- famílias semânticas de features;
- feature registry;
- linhagem semântica;
- Notebook 00;
- Semantic Data Understanding;
- Data Quality & Temporal Integrity.

---

## 23. Princípio da Decisão

> Uma feature preditiva é válida somente quando sua informação poderia ter
> existido dentro do limite real de decisão do modelo.

---

## 24. Status

**Aceito**

R1 adota `application_t0` como seu limite de observação.

Toda feature candidata deve receber uma classificação explícita de
disponibilidade temporal antes de tornar-se parte do conjunto certificado
de features de Application Risk.
