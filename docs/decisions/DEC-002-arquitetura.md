# DEC-002 — Arquitetura e organização

**Status:** Proposta

### Contexto

A aplicação será dividida inicialmente em três componentes principais: interface gráfica (GUI), interpretação de expressões matemáticas (Leitor) e execução de operações matemáticas (Cálculos).

É necessário definir uma arquitetura que mantenha esses componentes independentes, permitindo substituir ou modificar suas implementações sem comprometer o funcionamento dos demais.

Por exemplo, uma alteração na implementação das funções trigonométricas ou a substituição da interface gráfica não deve exigir modificações em todo o sistema.

### Decisão

Adotar uma arquitetura modular inspirada na **Arquitetura Hexagonal (Ports and Adapters)**, organizada em camadas de apresentação, aplicação e domínio.

Os componentes serão organizados da seguinte maneira:

- **Apresentação (GUI):** responsável pela interação com o usuário e exibição dos resultados.
- **Aplicação:** responsável por coordenar o processamento das expressões.
- **Parser (Leitor):** responsável por analisar expressões matemáticas e construir sua representação sintática (AST).
- **Evaluator (Avaliador):** responsável por percorrer a estrutura sintática e determinar a execução das operações.
- **Motor matemático (Cálculos):** responsável por disponibilizar as operações matemáticas, organizadas em módulos independentes.

As dependências devem respeitar a separação entre as camadas, mantendo o domínio matemático independente da interface gráfica e de detalhes externos.

Contratos e interfaces serão utilizados quando necessário para permitir a substituição de implementações sem comprometer os componentes que as utilizam.

### Justificativa

A arquitetura proposta permite separar responsabilidades e reduzir o acoplamento entre os componentes.

A utilização de princípios da Arquitetura Hexagonal facilita a substituição de implementações, enquanto a organização em camadas mantém as responsabilidades bem definidas.

Essa abordagem oferece flexibilidade para futuras expansões, como:
- Substituição da interface gráfica por uma interface web ou terminal.
- Substituição do parser por outra estratégia de interpretação.
- Substituição de implementações matemáticas específicas.
- Inclusão de novas operações sem comprometer os componentes existentes.

A proposta também evita a complexidade adicional de implementar integralmente uma arquitetura mais abrangente, como a Clean Architecture, para um projeto de pequeno porte.

### Impactos

**Positivos:**
- Redução do acoplamento entre interface, interpretação e cálculos.
- Possibilidade de testar os componentes isoladamente.
- Facilidade para substituir implementações específicas.
- Maior organização e manutenção do código.
- Possibilidade de reutilizar o núcleo matemático em diferentes interfaces.

**Negativos:**
- Necessidade de definir contratos entre determinados componentes.
- Maior quantidade inicial de módulos e arquivos.
- Possível aumento da complexidade para operações que poderiam ser implementadas diretamente.

### Alternativas consideradas

**1. MVC (Model-View-Controller)**

Não adotado como arquitetura principal porque sua separação entre Model, View e Controller não define, por si só, o isolamento necessário entre o interpretador e o motor matemático. Poderá ser utilizado internamente na camada de apresentação, caso seja conveniente.

**2. Clean Architecture**

Não adotada integralmente devido à complexidade adicional que sua implementação poderia introduzir para o escopo atual. Seus princípios de independência entre camadas e inversão de dependências poderão ser aproveitados.

**3. Arquitetura monolítica sem separação modular**

Descartada porque aumentaria o acoplamento entre os componentes e dificultaria a substituição de implementações específicas.