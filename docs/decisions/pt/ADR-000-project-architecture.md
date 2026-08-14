# ADR-000 — Arquitetura do Projeto

**Status:** Aceito  
**Tipo de Decisão:** Arquitetura  
**Escopo:** Todo o projeto

## Contexto

O projeto tem como objetivo evoluir de um credit scoring de aplicação para uma
capacidade mais ampla de inteligência de decisão em risco de crédito.

Uma estrutura tradicional baseada apenas em notebooks dificultaria a preservação
das decisões arquiteturais, definições semânticas, evolução dos modelos e
comunicação pública ao longo de múltiplas releases.

## Decisão

O projeto será organizado como uma plataforma analítica evolutiva com
quatro releases principais:

1. Application Risk Core
2. Application Risk 360
3. External Risk Intelligence
4. Behavioural Risk

Uma release preliminar — R0 — estabelecerá a fundação de domínio e semântica
antes do início do desenvolvimento dos modelos.

A arquitetura separará:

- notebooks para a narrativa analítica;
- módulos Python para lógica reutilizável;
- artefatos de ontologia para definições semânticas;
- ADRs para decisões arquiteturais;
- testes para qualidade de engenharia;
- GitHub Pages para comunicação pública.

## Consequências

### Positivas

- as decisões analíticas tornam-se rastreáveis;
- a semântica torna-se explícita;
- os notebooks permanecem focados;
- a lógica reutilizável pode ser testada;
- releases posteriores podem evoluir sem redesenhar o projeto;
- o portfólio público reflete a evolução real da solução.

### Trade-offs

- é necessária mais documentação;
- as etapas iniciais do projeto contêm menos código de modelagem;
- algumas decisões precisam ser formalizadas antes da implementação.

## Princípio Orientador

> O modelo não é o produto. A capacidade de decisão é o produto.
