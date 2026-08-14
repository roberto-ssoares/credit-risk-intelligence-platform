# ADR-002 — Escopo Application-Only para a Release 1

**Status:** Aceito  
**Tipo de Decisão:** Escopo Analítico  
**Escopo:** R1 — Application Risk Core  
**Release:** R0 — Fundação de Domínio e Semântica  
**Data:** 2026-08-13

---

## 1. Contexto

A Credit Risk Intelligence Platform segue uma arquitetura analítica evolutiva.

O ADR-001 estabeleceu que Application Risk será desenvolvido antes de Behaviour Risk.

A próxima decisão arquitetural é definir o limite de informação da primeira
release de modelagem.

O ecossistema disponível do Home Credit contém múltiplos datasets relacionados,
incluindo:

- dados de application;
- histórico de bureau;
- histórico de bureau balance;
- applications anteriores;
- comportamento POS/CASH anterior;
- comportamento de cartão de crédito anterior.

Utilizar todos os dados disponíveis desde o início poderia melhorar a performance
preditiva, mas eliminaria um baseline analítico importante:

> Quanta informação de risco já está contida no próprio snapshot da application?

Sem esse baseline, o projeto não conseguiria medir o valor incremental fornecido
pelas camadas posteriores de informação.

---

## 2. Problema

Se R1 combinar imediatamente dados de application com todas as fontes históricas,
o projeto perde a capacidade de responder a várias perguntas importantes:

- Quão forte é o sinal utilizando somente application?
- Quais famílias semânticas são úteis antes do enriquecimento histórico?
- Quanto a informação de bureau melhora a discriminação?
- Quanto os relacionamentos anteriores melhoram a calibração?
- Dados adicionais melhoram as decisões o suficiente para justificar seu custo?
- Qual camada de informação gera o maior ganho marginal?
- Quais fontes aumentam a complexidade sem valor de negócio proporcional?

Um modelo totalmente enriquecido construído desde o início otimizaria
prematuramente a performance, enfraquecendo a arquitetura experimental e de
decisão do projeto.

---

## 3. Decisão

R1 — Application Risk Core utilizará somente:

- `application_train`
- `application_test`

Nenhuma fonte adicional do Home Credit será incorporada ao conjunto analítico
de features de R1.

O limite de informação de R1 é, portanto:

    Customer
       │
       ▼
    CreditApplication
       │
       ├── perfil do solicitante
       ├── informações demográficas
       ├── informações do domicílio
       ├── informações de emprego
       ├── informações de renda
       ├── características do crédito solicitado
       ├── scores externos disponíveis no momento da application
       └── atributos derivados disponíveis no momento da application
                    │
                    ▼
              Application Risk
                    │
                    ▼
                PD / Score
                    │
                    ▼
              Credit Decision

R1 permanecerá intencionalmente como um baseline analítico application-only.

---

## 4. Fontes de Dados Aprovadas

### DS-R1-001 — application_train

Aprovado para:

- compreensão semântica dos dados;
- análise de qualidade de dados;
- análise do target;
- feature engineering;
- desenvolvimento de modelos;
- validação de modelos;
- construção do score;
- simulação de política de decisão.

O dataset contém o target observado necessário ao aprendizado supervisionado.

### DS-R1-002 — application_test

Aprovado para:

- comparação estrutural com os dados de treinamento;
- inferência;
- verificações de consistência do pipeline;
- scoring/submission final;
- avaliação de disponibilidade de features em cenário semelhante à produção.

O dataset não contém o target e, portanto, não pode ser utilizado no ajuste
supervisionado do modelo.

---

## 5. Fontes Explicitamente Adiadas

Os seguintes datasets estão excluídos de R1:

### Adiados para R2 — Application Risk 360

- `bureau`
- `bureau_balance`
- `previous_application`
- `POS_CASH_balance`
- `credit_card_balance`

Sua exclusão de R1 é metodológica, não um julgamento de que sejam irrelevantes.

Eles são deliberadamente reservados para o próximo experimento:

> Qual é o valor incremental da informação histórica quando adicionada ao
> Application Risk Core?

---

## 6. Regra de Inclusão

Um campo pode ser considerado para R1 somente quando todas as condições abaixo
forem satisfeitas:

1. existe no dataset de application aprovado;
2. seu significado de negócio pode ser identificado;
3. sua granularidade analítica é compatível com o registro da application;
4. sua disponibilidade no ponto de observação da application pode ser defendida;
5. não revela informações futuras do outcome;
6. seu uso não viola guardrail analítico ou de governança.

A presença física em `application_train` é, portanto, necessária, mas não
suficiente, para aprovação da feature.

---

## 7. Distinção Importante

Este ADR aprova os **datasets**, não todos os campos dentro deles.

A seguinte afirmação é inválida:

> "A coluna está em application_train, portanto é automaticamente segura."

Toda feature candidata ainda deve passar por revisão semântica, temporal e de
leakage.

A lógica correta é:

    Dataset aprovado
          │
          ▼
    Campo candidato
          │
          ▼
    Validação semântica
          │
          ▼
    Validação temporal
          │
          ▼
    Validação de leakage
          │
          ▼
    Aprovação da feature

Essa distinção será operacionalizada por ADRs posteriores.

---

## 8. Granularidade Analítica

A granularidade analítica de R1 é:

> uma linha = uma solicitação de crédito

Espera-se que o identificador primário represente o registro de
application/cliente utilizado no dataset de application do Home Credit.

O papel semântico exato do identificador será verificado durante o
Semantic Data Understanding.

Qualquer transformação que altere a granularidade deve ser explicitamente
documentada.

Por exemplo:

    linha de application de origem
             │
             ▼
      mapeamento semântico
             │
             ▼
       vetor de features
             │
             ▼
     uma linha de application

R1 não deve introduzir estruturas longitudinais cliente-mês ou conta-mês.

---

## 9. Limite do Target

R1 é um problema de classificação binária supervisionada.

O conceito de target representa dificuldade futura de pagamento/comportamento
relacionado a default associado ao outcome da application disponível no
dataset de treinamento.

Entretanto, a definição operacional precisa do target **não é finalizada por
este ADR**.

Ela será formalizada em:

> ADR-003 — Default Outcome Definition

Até que ADR-003 seja aceito:

- `TARGET` é tratado como o outcome de modelagem fornecido;
- sua interpretação semântica permanece provisória;
- nenhuma definição de negócio mais forte de default deve ser presumida.

---

## 10. Famílias Semânticas para R1

R1 pode organizar as features de application em famílias semânticas como:

- identidade e controle da application;
- perfil demográfico;
- estrutura do domicílio;
- perfil de emprego;
- renda e capacidade financeira;
- características do crédito solicitado;
- perfil patrimonial e habitacional;
- sinais externos de risco disponíveis no momento da application;
- indicadores do círculo social;
- indicadores de consultas a bureau no momento da application;
- flags de documentação;
- indicadores de maturidade temporal.

Essas famílias são contêineres conceituais.

Elas não implicam que todos os campos associados serão utilizados pelo modelo.

A classificação semântica apoiará:

> Conceito de Negócio → Campo de Dados → Feature → Modelo → Decisão

---

## 11. O que R1 Foi Projetado para Aprender

R1 não é meramente um "primeiro modelo simples".

Ele foi projetado para estabelecer quatro baselines.

### Baseline A — Baseline de Dados

Que informação existe no snapshot da application?

### Baseline B — Baseline Estatístico

Quanta discriminação a informação application-only consegue fornecer?

### Baseline C — Baseline Semântico

Quais conceitos de negócio contribuem com sinal útil de risco?

### Baseline D — Baseline de Decisão

Quais trade-offs entre aprovação e risco podem ser suportados antes do
enriquecimento histórico?

Esses baselines tornam-se o ponto de comparação para R2 e R3.

---

## 12. Valor Incremental da Informação

Releases posteriores serão avaliadas relativamente a R1.

Conceitualmente:

    Performance(R1)
          │
          ▼
    + Camada Histórica
          │
          ▼
    Performance(R2)

Então:

    Valor Incremental R2
      =
    Valor(R2) - Valor(R1)

A mesma lógica será aplicada a R3.

O valor incremental não deve ser medido apenas por ROC-AUC.

Dimensões candidatas incluem:

- melhoria de KS;
- melhoria de Gini;
- melhoria de calibração;
- mudança na taxa de aprovação;
- mudança na bad rate;
- melhoria de estabilidade;
- redução da incerteza;
- complexidade operacional;
- latência;
- custo de aquisição;
- carga de governança.

---

## 13. Princípio de Complexidade do Modelo

R1 separará **complexidade da informação** de **complexidade do algoritmo**.

O projeto não deve presumir que complexidade algorítmica adicional compense
informação limitada ou de baixa qualidade.

Portanto, R1 deve permitir comparação entre:

- baseline estatístico interpretável;
- modelos challenger mais flexíveis.

Isso permite duas perguntas independentes:

### Pergunta sobre informação

Quanto os dados de application conseguem explicar?

### Pergunta sobre algoritmo

Quanta performance adicional vem de um estimador mais flexível?

Essa separação é essencial para a interpretação experimental posterior.

---

## 14. Ações Proibidas em R1

As seguintes ações são proibidas, salvo se este ADR for substituído.

### P-R1-001 — Enriquecimento Histórico Multi-source

Não fazer join com:

- bureau;
- bureau balance;
- previous application;
- POS/CASH balance;
- credit-card balance.

### P-R1-002 — Modelagem Temporal Comportamental

Não criar:

- observações cliente-mês;
- observações conta-mês;
- janelas móveis pós-originação;
- variáveis de tendência comportamental.

### P-R1-003 — Enriquecimento com Informação Futura

Não incluir dados produzidos após o ponto de observação da application.

### P-R1-004 — Enriquecimento Externo Silencioso

Não adicionar datasets externos sem uma nova decisão arquitetural.

### P-R1-005 — Contaminação do Benchmark

Não alterar a definição de R1 após o início de R2 apenas para melhorar
retrospectivamente o baseline.

Qualquer mudança material em R1 após a certificação do baseline deve ser
versionada.

---

## 15. Contrato do Experimento

R1 é considerado o Application Risk Core certificado quando tiver produzido:

### Evidências de dados

- inventário semântico;
- relatório de qualidade de dados;
- avaliação de integridade temporal;
- registro de features aprovadas.

### Evidências de modelagem

- baseline estatístico;
- pelo menos um modelo challenger;
- evidências de validação;
- análise de calibração.

### Evidências de risco

- ROC-AUC;
- KS;
- Gini;
- rank ordering;
- bandas de score/risco.

### Evidências de decisão

- análise inicial de threshold;
- simulação de aprovação;
- análise de bad rate;
- interpretação da política de decisão.

### Evidências de governança

- linhagem de features;
- revisão de leakage;
- limitações;
- evidências de reprodutibilidade.

O desafio de negócio original já enfatiza KS, Gini, ordenação do score e
capacidade de produção, que permanecem dimensões importantes de avaliação
para a plataforma.

---

## 16. Release Gate

R1 pode avançar para R2 somente quando o baseline do Application Risk Core
estiver suficientemente documentado para suportar uma comparação válida
antes/depois.

O gate R1 → R2 exige:

- definição do target aceita;
- ponto de observação aceito;
- disponibilidade das features revisada;
- controles de leakage estabelecidos;
- modelo baseline congelado/versionado;
- métricas de avaliação registradas;
- simulação de decisão registrada;
- limitações conhecidas documentadas.

Se essas condições não forem satisfeitas, o enriquecimento histórico não deve
começar.

---

## 17. Alternativas Consideradas

### Alternativa A — Utilizar todos os datasets do Home Credit em R1

Rejeitada.

Motivo:

Maximizaria a informação inicial, mas destruiria o benchmark application-only
e obscureceria o valor incremental da informação.

### Alternativa B — Utilizar application + bureau em R1

Rejeitada.

Motivo:

O histórico de bureau é estrategicamente importante o suficiente para merecer
sua própria análise de valor incremental.

### Alternativa C — Selecionar datasets de acordo com feature importance preliminar

Rejeitada.

Motivo:

A inclusão de datasets deve seguir a arquitetura analítica, e não resultados
de modelagem exploratória.

---

## 18. Consequências

### Positivas

- baseline analítico limpo;
- evolução do projeto interpretável;
- controle de leakage facilitado;
- valor marginal de novas fontes mensurável;
- menor complexidade inicial de integração;
- desenho experimental mais forte;
- storytelling de negócio mais claro;
- comunicação de portfólio facilitada.

### Trade-offs

- R1 pode ter performance inferior a um modelo totalmente enriquecido;
- sinal histórico útil é intencionalmente adiado;
- algumas perguntas de negócio ainda não poderão ser respondidas;
- R2 exigirá trabalho adicional de engenharia.

Esses trade-offs são aceitos.

O objetivo de R1 não é produzir a máxima performance preditiva possível.

O objetivo é estabelecer um **Application Risk Core certificado e interpretável**.

---

## 19. ADRs Relacionados

Depende de:

- ADR-001 — Application Risk Before Behaviour Risk

Prepara:

- ADR-003 — Default Outcome Definition
- ADR-004 — Feature Availability at t0
- ADR-005 — No Post-Outcome Leakage

Suporta futuramente:

- R2 — Application Risk 360
- R3 — External Risk Intelligence

---

## 20. Princípio da Decisão

> O primeiro modelo deve estabelecer o que o snapshot da application conhece
> antes de perguntar o que dados adicionais podem acrescentar.

---

## 21. Status

**Aceito**

R1 é formalmente definida como uma release analítica application-only utilizando
`application_train` e `application_test`.

Qualquer expansão do limite de informação de R1 exige uma decisão arquitetural
nova ou substituta.
