# ADR-005 — Sem Leakage Pós-Outcome

**Status:** Aceito  
**Tipo de Decisão:** Integridade Analítica e Governança de Modelo  
**Escopo:** R1 — Application Risk Core  
**Release:** R0 — Fundação de Domínio e Semântica  
**Data:** 2026-08-13

---

## 1. Contexto

A Credit Risk Intelligence Platform desenvolve R1 como uma capacidade de
decisão de Application Risk.

As decisões arquiteturais anteriores estabeleceram:

- Application Risk precede Behaviour Risk;
- R1 utiliza somente `application_train` e `application_test`;
- o outcome canônico de modelagem é `PaymentDifficultyOutcome`;
- preditores devem representar informação disponível em `application_t0`
  ou antes.

Essas decisões estabelecem o limite temporal do problema de modelagem.

Entretanto, disponibilidade temporal por si só não é suficiente para garantir
validade analítica.

Informação sobre o outcome pode entrar no processo de modelagem por múltiplos
caminhos, incluindo:

- variáveis target diretas;
- variáveis derivadas do target;
- informação pós-outcome;
- agregações;
- transformações;
- preprocessing;
- seleção de features;
- divisão dos datasets;
- validação do modelo.

Portanto, a prevenção de leakage deve ser aplicada a todo o pipeline analítico.

---

## 2. Problema

Data leakage ocorre quando informação indisponível para uma predição legítima
em produção influencia o desenvolvimento ou a avaliação do modelo.

Isso pode produzir:

- performance preditiva irrealisticamente alta;
- comportamento instável em produção;
- feature importance inválida;
- comparações enganosas entre modelos;
- métricas de validação otimistas;
- simulações de decisão incorretas;
- falsa confiança no valor de negócio.

Leakage, portanto, não é apenas um bug de modelagem.

É uma violação do contrato analítico de decisão.

---

## 3. Decisão

R1 adota uma política rigorosa de ausência de leakage.

Nenhuma informação gerada por, dependente de, ou indevidamente informada pelo
futuro `PaymentDifficultyOutcome` pode influenciar preditores, preprocessing,
feature engineering, seleção de features, ajuste do modelo ou validação.

O limite orientador é:

    Informação disponível
       em/antes de t0
            │
            ▼
       Espaço de Features
            │
            ▼
      Treinamento do Modelo
            │
            ▼
        Predição
            │
            ▼
    --------------------- limite temporal
            │
            ▼
    Performance futura do empréstimo
            │
            ▼
    PaymentDifficultyOutcome

A informação não deve viajar para trás através desse limite.

---

## 4. Taxonomia de Leakage

R1 reconhece pelo menos sete classes de leakage.

### L-001 — Direct Target Leakage

O próprio target, ou uma representação equivalente, entra no conjunto de
preditores.

Exemplo:

    TARGET
       │
       ▼
    predictor

Status:

`PROIBIDO`

### L-002 — Post-t0 Temporal Leakage

Um preditor contém informação gerada após `application_t0`.

Conceitualmente:

    application_t0
         │
         ▼
    pagamento futuro
         │
         ▼
      feature

Status:

`PROIBIDO`

### L-003 — Target Proxy Leakage

Uma variável não contém TARGET explicitamente, mas atua como proxy quase direto
do outcome observado.

Exemplos conceituais incluem campos produzidos por:

- cobrança;
- processos de write-off;
- resolução de inadimplência;
- workflows dependentes do outcome.

Status:

`PROIBIDO quando o proxy depende de informação futura do outcome`

Alta correlação, isoladamente, não comprova leakage.

A linhagem semântica e temporal deve ser investigada.

### L-004 — Aggregation Leakage

Uma feature é calculada utilizando observações que se estendem além do limite
válido de observação.

Exemplo:

    histórico do cliente
    ├── antes de t0
    ├── antes de t0
    └── depois de t0
          │
          ▼
       agregação
          │
          ▼
        feature

Mesmo quando a função de agregação é legítima, sua janela de observação pode
não ser.

Status:

`PROIBIDO`

### L-005 — Cross-Split Leakage

Informações de observações de validação ou teste influenciam o treinamento.

Exemplos incluem:

- entidades duplicadas entre partições incompatíveis;
- observações relacionadas por grupo distribuídas incorretamente;
- estatísticas derivadas do teste utilizadas no treinamento;
- particionamento informado pelo target.

Status:

`PROIBIDO`

### L-006 — Preprocessing Leakage

Uma transformação de preprocessing aprende parâmetros a partir de informações
fora da partição de treinamento.

Exemplos:

- imputação utilizando o dataset completo;
- scaling antes da divisão train/validation;
- encoding de categorias ajustado globalmente;
- seleção de features utilizando todas as observações;
- transformações supervisionadas ajustadas antes da divisão.

Padrão correto:

    TRAIN
      │
      ▼
    fit preprocessing
      │
      ├────────► transform TRAIN
      └────────► transform VALIDATION / TEST

Não:

    FULL DATA
       │
       ▼
    fit preprocessing
       │
       ▼
      split

Status:

`PROIBIDO`

### L-007 — Validation Leakage

A interação repetida com resultados de validação ou teste faz com que eles
passem a integrar efetivamente o processo de treinamento.

Exemplos incluem:

- decisões repetidas de hiperparâmetros contra o conjunto final de teste;
- decisões de features baseadas na performance do holdout final;
- ajuste de threshold em dados de avaliação destinados a permanecer intocados;
- reporte do melhor resultado entre experimentos repetidos sem controle.

Status:

`PROIBIDO`

---

## 5. Leakage É uma Propriedade de Linhagem

Leakage nem sempre pode ser detectado pelo nome da feature.

Uma feature pode parecer inofensiva enquanto sua linhagem é inválida.

Portanto:

    Feature
       │
       ▼
    Transformação
       │
       ▼
    Campos de Origem
       │
       ▼
    Eventos de Origem
       │
       ▼
    Tempo de Referência
       │
       ▼
    Dependência do Outcome
       │
       ▼
    Classificação de Leakage

O projeto deve avaliar o caminho pelo qual a informação chega ao modelo.

---

## 6. Contrato de Revisão de Leakage

Toda feature candidata deverá eventualmente suportar os seguintes metadados:

| Atributo | Significado |
|---|---|
| feature_name | Feature analítica |
| source_dataset | Fonte física |
| source_fields | Entradas originais |
| reference_time | Tempo representado |
| availability_class | Disponibilidade relativa a t0 |
| transformation | Derivação da feature |
| observation_window | Período utilizado pela agregação |
| target_dependency | Dependência conhecida do outcome |
| leakage_class | Taxonomia de leakage |
| leakage_risk | Baixo / Médio / Alto / Certo |
| review_status | Pendente / Aprovada / Quarentena / Rejeitada |
| rationale | Justificativa da revisão |

---

## 7. Isolamento Direto do Target

TARGET é necessário para aprendizado supervisionado, mas deve permanecer
isolado da matriz de preditores.

Padrão canônico:

    application_train
          │
          ├──────────────► X
          │                 predictors
          │
          └──────────────► y
                            TARGET

O target não deve participar da geração de features, salvo quando uma
transformação pertencer explicitamente a um método supervisionado somente de
treinamento dentro do pipeline de validação.

---

## 8. Regra para Features Derivadas

Para:

    F = f(X1, X2, ..., Xn)

a feature derivada é válida somente se:

1. toda entrada necessária for temporalmente válida;
2. a transformação não utilizar o outcome indevidamente;
3. parâmetros ajustados da transformação forem aprendidos apenas na partição
   apropriada de treinamento;
4. a feature puder ser reproduzida no momento da inferência.

Feature engineering não pode neutralizar leakage.

---

## 9. Missingness e Leakage

Indicadores de missingness podem ser preditores válidos quando o próprio
missingness é observável em t0.

Entretanto, o projeto deve investigar se o missingness é criado por:

- processo de application;
- disponibilidade do sistema de origem;
- processamento downstream;
- processos dependentes do outcome.

Um flag de valor ausente gerado após a observação do outcome pode, por si só,
vazar informação.

Portanto:

`missingness != automaticamente seguro`

---

## 10. Scores Externos e Sinais Derivados de Risco

Scores externos disponíveis no momento da application podem conter forte
informação preditiva sem necessariamente representar leakage.

Forte capacidade preditiva não é evidência de leakage.

A pergunta de revisão é:

> Esse sinal estava legitimamente disponível ao processo de decisão em t0?

Se sim, pode permanecer elegível.

Se a disponibilidade ou linhagem for incerta, deve ser colocado em quarentena
conforme ADR-004.

---

## 11. Princípio Split-before-fit

Todas as transformações que aprendem informação a partir dos dados devem
respeitar o limite de validação.

O padrão default é:

    Dados Brutos de Desenvolvimento
            │
            ▼
          Split
       ┌────┴────┐
       ▼         ▼
     Train     Validation
       │
       ▼
    etapas FIT
       │
       ├────────────► transform Train
       │
       └────────────► transform Validation

Exemplos incluem:

- imputação;
- scaling;
- encoding;
- seleção supervisionada de features;
- redução de dimensionalidade;
- resampling;
- target encoding.

Essas operações devem preferencialmente ser encapsuladas em pipelines
reproduzíveis.

---

## 12. Isolamento do Dataset de Teste

`application_test` representa um dataset semelhante à inferência.

Pode ser utilizado para:

- comparação de schema;
- validação da disponibilidade das features;
- compatibilidade das transformações;
- inferência.

Não deve ser utilizado para:

- selecionar features com base em performance preditiva;
- ajustar hiperparâmetros do modelo;
- ajustar estatísticas de preprocessing;
- estimar transformações dependentes do target.

---

## 13. Estratégia de Detecção de Leakage

R1 combinará múltiplos mecanismos de detecção.

### Revisão Semântica

Perguntar:

> O que esta feature realmente significa?

### Revisão Temporal

Perguntar:

> Quando esta informação poderia ter se tornado conhecida?

### Revisão de Linhagem

Perguntar:

> De quais eventos de origem e transformações ela foi produzida?

### Revisão Estatística

Investigar:

- poder preditivo suspeitamente alto;
- separação quase perfeita;
- correlações anormais;
- variáveis individuais inesperadamente fortes.

Anomalias estatísticas disparam investigação.

Elas não comprovam leakage de forma independente.

### Revisão de Reprodutibilidade

Perguntar:

> Esta feature pode ser reproduzida ao pontuar uma application genuinamente nova?

Se não, ela não pode fazer parte do pipeline certificado de inferência.

---

## 14. Leakage Registry

O projeto manterá um artefato de revisão de leakage.

Estrutura sugerida:

    feature_name
    semantic_family
    source_dataset
    reference_time
    availability_at_t0
    target_dependency
    leakage_class
    leakage_risk
    review_status
    rationale
    reviewer
    review_date
    version

Exemplo:

    feature_name:
      TARGET

    target_dependency:
      direct

    leakage_class:
      L-001_DIRECT_TARGET

    leakage_risk:
      certain

    review_status:
      rejected

---

## 15. Guardrails

### G-019 — Isolamento do Target

O outcome de modelagem deve permanecer isolado da matriz de preditores.

### G-020 — Sem Fluxo de Informação para Trás

Informação gerada após t0 não deve influenciar uma predição no momento da
application.

### G-021 — Split Before Fit

Qualquer etapa de preprocessing dependente dos dados deve ser ajustada utilizando
somente a partição apropriada de treinamento.

### G-022 — Test Não É Informação de Treinamento

Dados de inferência/teste não devem influenciar o ajuste ou a seleção do modelo.

### G-023 — Janelas de Agregação Devem Ser Explícitas

Toda agregação temporal deve declarar sua janela de observação.

### G-024 — Performance Suspeita Exige Investigação

Performance preditiva inesperadamente forte deve disparar revisão de leakage.

### G-025 — Revisão de Leakage Precede Certificação da Feature

Nenhuma feature entra no conjunto certificado de R1 sem status de leakage.

### G-026 — Reprodutibilidade em Produção

Um preditor certificado deve ser reproduzível dentro do limite real de
informação da inferência.

### G-027 — Decisões de Leakage São Versionadas

Classificações e exceções de leakage devem ser documentadas e versionadas.

---

## 16. Consequência para a Validação do Modelo

A arquitetura de validação torna-se parte da governança de leakage.

O projeto deve documentar explicitamente:

- partição de train;
- partição de validation;
- estratégia de holdout final;
- estratégia de cross-validation;
- escopo do preprocessing;
- escopo da seleção de features;
- escopo do tuning de hiperparâmetros;
- escopo da seleção de threshold.

A avaliação do modelo, portanto, não é independente da governança de dados.

---

## 17. Stage Gate

R1 não pode entrar no desenvolvimento certificado do modelo até que:

- TARGET esteja isolado;
- a disponibilidade das features tenha sido revisada;
- os preditores candidatos tenham classificações de leakage;
- semânticas temporais desconhecidas estejam em quarentena;
- os limites de preprocessing estejam definidos;
- a arquitetura de validação esteja documentada;
- as responsabilidades de train/test estejam explícitas.

A evidência resultante contribui para:

`R1 Leakage & Temporal Integrity Report`

---

## 18. Consequência Ontológica

A governança de leakage deve posteriormente ser representada semanticamente.

Conceitualmente:

    Feature
       │
       ├── DERIVED_FROM ─────► SourceField
       ├── AVAILABLE_AT ─────► ApplicationTime
       ├── HAS_REFERENCE_TIME ► ReferenceTime
       └── HAS_LEAKAGE_STATUS ► LeakageAssessment

    PaymentDifficultyOutcome
       │
       └── OBSERVED_AFTER ───► ApplicationTime

Isso permite que a validade temporal se torne conhecimento consultável, em vez
de apenas documentação em notebook.

---

## 19. Relação com ADR-004

ADR-004 pergunta:

> Esta informação estava disponível em t0?

ADR-005 pergunta:

> Esta informação pode chegar ao modelo sem violar o limite do outcome ou
> da validação?

Portanto:

    Disponibilidade da feature
           │
           ▼
        ADR-004
           │
           ▼
    Integridade de leakage
           │
           ▼
        ADR-005
           │
           ▼
    Feature Certificada

Ambas as condições são necessárias.

---

## 20. Alternativas Consideradas

### Alternativa A — Detectar leakage apenas pela performance do modelo

Rejeitada.

Leakage pode permanecer oculto mesmo quando a performance parece plausível.

### Alternativa B — Revisar apenas colunas físicas de origem

Rejeitada.

Leakage pode ser introduzido durante feature engineering e preprocessing.

### Alternativa C — Tratar leakage apenas como preocupação de modelagem

Rejeitada.

Leakage abrange semântica dos dados, arquitetura temporal, transformações e
validação.

### Alternativa D — Governança de leakage em todo o pipeline

Aceita.

Isso fornece a proteção analítica e semelhante à produção mais forte.

---

## 21. Consequências

### Positivas

- validação mais confiável;
- estimativas realistas de performance;
- maior reprodutibilidade em produção;
- governança explícita de features;
- feature engineering mais segura;
- melhor documentação de risco de modelo;
- integridade temporal rastreável.

### Trade-offs

- esforço adicional de revisão;
- arquitetura de preprocessing mais rigorosa;
- algumas features de alta performance podem ser rejeitadas;
- experimentos exigem maior disciplina.

Esses trade-offs são aceitos.

Performance obtida por meio de informação inválida não possui valor de decisão.

---

## 22. ADRs Relacionados

Depende de:

- ADR-001 — Application Risk Before Behaviour Risk
- ADR-002 — Application-Only Scope for Release 1
- ADR-003 — Credit Risk Outcome Definition
- ADR-004 — Feature Availability at t0

Alimenta:

- `domain_vocabulary.yaml`
- `credit_risk_ontology.yaml`
- `semantic_lineage.yaml`
- feature registry;
- leakage registry;
- Notebook 00;
- Semantic Data Understanding;
- Data Quality & Temporal Integrity;
- Model Validation.

---

## 23. Princípio da Decisão

> A informação pode influenciar uma predição somente por meio de um caminho
> que existiria legitimamente quando essa predição fosse realizada.

---

## 24. Status

**Aceito**

R1 adota governança de leakage em todo o pipeline.

Validade temporal, linhagem das features, limites de preprocessing e isolamento
da validação são componentes obrigatórios do Application Risk Core certificado.
