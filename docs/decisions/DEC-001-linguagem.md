# DEC-001 — Escolha da linguagem de programação

**Status:** Aceita

### Contexto

É necessário escolher uma linguagem de programação para desenvolver a calculadora científica, considerando aspectos como desempenho na execução de operações matemáticas, disponibilidade de bibliotecas, facilidade de manutenção, legibilidade e familiaridade da equipe com a tecnologia.

A linguagem escolhida deverá permitir a implementação do interpretador de expressões matemáticas, das operações básicas e avançadas e dos recursos trigonométricos, mantendo a possibilidade de utilizar implementações externas caso sejam identificados gargalos de desempenho.

### Decisão

Adotar **Python** como linguagem principal para o desenvolvimento da aplicação.

### Justificativa

Python foi escolhido pelos seguintes motivos:

- **Familiaridade:** a equipe possui conhecimento prévio da linguagem, reduzindo o tempo de desenvolvimento.
- **Legibilidade:** possui sintaxe clara e facilita a compreensão e manutenção do código.
- **Escritabilidade:** permite implementar funcionalidades com menor quantidade de código, favorecendo a produtividade.
- **Ecossistema:** disponibiliza bibliotecas consolidadas para operações matemáticas, processamento numérico e desenvolvimento de interfaces gráficas.
- **Extensibilidade:** permite integrar bibliotecas externas e componentes implementados em outras linguagens quando necessário.

A escolha prioriza a produtividade e a facilidade de manutenção, considerando que o desempenho esperado para o escopo inicial não exige necessariamente uma linguagem de baixo nível.

### Impactos

**Positivos:**
- Redução do tempo de desenvolvimento devido à familiaridade da equipe.
- Facilidade de implementação e manutenção do interpretador.
- Disponibilidade de bibliotecas matemáticas consolidadas.
- Facilidade de integração com componentes externos.

**Negativos:**
- Desempenho potencialmente inferior ao de linguagens compiladas em operações computacionalmente intensivas.
- Dependência de bibliotecas externas para determinadas funcionalidades.
- Possibilidade de necessidade de otimização ou substituição de componentes caso sejam identificados gargalos.

**Mitigações:**
- Priorizar bibliotecas matemáticas consolidadas para operações que exigem maior desempenho.
- Realizar testes de desempenho para identificar possíveis gargalos.
- Isolar componentes críticos por meio de contratos, permitindo substituir suas implementações por alternativas mais eficientes, inclusive desenvolvidas em outras linguagens.
- Utilizar integrações entre linguagens somente quando houver necessidade comprovada.

### Alternativas consideradas

**1. Rust**

Linguagem com foco em desempenho, segurança de memória e concorrência. Apesar de oferecer vantagens nesses aspectos, apresenta uma curva de aprendizado maior para a equipe e não oferece benefícios suficientemente relevantes para justificar sua adoção no escopo inicial.

**2. C/C++**

Linguagens que oferecem alto desempenho e controle sobre recursos computacionais. Entretanto, apresentam maior complexidade de desenvolvimento e manutenção quando comparadas ao Python. O ganho de desempenho potencial não justifica o custo adicional para as necessidades iniciais do projeto.

**3. Go**

Linguagem com bom desempenho, simplicidade e suporte à concorrência. Entretanto, seu ecossistema para desenvolvimento de interfaces gráficas e determinadas operações matemáticas é menos conveniente para as necessidades e familiaridade da equipe em comparação ao Python.