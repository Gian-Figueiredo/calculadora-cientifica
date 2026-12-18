# Calculadora Científica — Vision Document

## 1. Visão do projeto

### 1.1. Contextualização

As calculadoras científicas tradicionais online permitem realizar operações matemáticas complexas, mas algumas apresentam limitações na interpretação de expressões completas. Em geral, o usuário precisa executar os cálculos em etapas, inserindo cada operação separadamente e aguardando o resultado para continuar. Por exemplo, para calcular `25 + 10 - 5`, pode ser necessário realizar primeiro a adição e, em seguida, subtrair o valor restante.

Essa limitação torna-se ainda mais evidente em expressões que envolvem múltiplas operações, funções matemáticas e diferentes níveis de precedência, como `ln(10) * 25 - 5 / (10 - sqrt(4))`. Nesses casos, o usuário precisa conhecer a ordem correta de execução e organizar manualmente as operações na calculadora.

Diante disso, este projeto propõe o desenvolvimento de uma calculadora científica capaz de interpretar e processar expressões matemáticas completas, respeitando as regras de precedência e associatividade dos operadores. A aplicação tem como principais objetivos **agilizar a realização de cálculos** e **simplificar a interação do usuário**, permitindo que expressões sejam inseridas integralmente, sem a necessidade de dividir manualmente os cálculos em várias etapas.

### 1.2. Objetivos

- Permitir a interpretação e execução de expressões matemáticas completas.
- Simplificar a realização de cálculos científicos.
- Respeitar as regras matemáticas de precedência, associatividade e domínio das operações.
- Oferecer recursos para reutilização de resultados e consulta de operações anteriores.

## 2. Escopo

A aplicação terá como escopo a realização de operações matemáticas no conjunto dos números reais, abrangendo operações básicas, avançadas, trigonométricas, constantes matemáticas, conversões angulares, variáveis e histórico de operações.

O interpretador deverá identificar expressões inválidas, operações matematicamente indefinidas e resultados que não pertençam ao conjunto numérico suportado.

A implementação de operações com números complexos, cálculos simbólicos e conversões de unidades não faz parte do escopo inicial.

## 3. Regras de negócio

- **RN01** - As expressões matemáticas devem respeitar a precedência e a associatividade dos operadores.
- **RN02** - Não é permitido realizar divisões cujo divisor seja zero.
- **RN03** - O argumento de um logaritmo real deve ser um número real positivo.
- **RN04** - Não é permitido calcular raízes de índice par de números negativos.
- **RN05** - A base de um logaritmo deve ser um número real positivo diferente de 1.
- **RN06** - As operações de potenciação devem produzir resultados pertencentes ao conjunto dos números reais.
- **RN07** - Não é permitido realizar operações de resto cujo divisor seja zero.
- **RN08** - As operações de resto devem respeitar a convenção euclidiana, garantindo que o resto seja não negativo e menor que o módulo do divisor:

  $$
  a = bq + r \quad \Rightarrow \quad 0 \leq r < |b|
  $$

- **RN09** - Os argumentos das funções trigonométricas devem ser interpretados em radianos após a conversão de entradas expressas em graus.
- **RN10** - Não é permitido calcular tangente ou secante nos pontos em que:

  $$
  x = \frac{\pi}{2} + k\pi,\quad k \in \mathbb{Z}
  $$

- **RN11** - Não é permitido calcular cotangente ou cossecante nos pontos em que:

  $$
  x = k\pi,\quad k \in \mathbb{Z}
  $$

- **RN12** - Todas as operações devem produzir resultados pertencentes ao conjunto dos números reais.

## 4. Requisitos funcionais

- **RF01** - O sistema deve permitir operações básicas (adição, subtração, divisão e multiplicação).
- **RF02** - O sistema deve permitir a exibição de um histórico volátil das operações realizadas durante a sessão atual, desde a inicialização até o encerramento da aplicação.
- **RF03** - O sistema deve permitir armazenar os resultados de operações em variáveis, utilizando o operador `<-` e identificadores compostos por um único caractere alfabético de A a Z.
- **RF04** - O sistema deve permitir operações avançadas (potenciação, logaritmos, radiciação, módulo e resto).
- **RF05** - O sistema deve disponibilizar constantes matemáticas conhecidas (π, número de Euler e número de ouro).
- **RF06** - O sistema deve disponibilizar operações trigonométricas (seno, cosseno, tangente, secante, cossecante e cotangente).
- **RF07** - O sistema deve permitir conversões de graus para radianos.
- **RF08** - O sistema deve identificar divisões e operações de resto com divisor igual a zero e informar ao usuário.
- **RF09** - O sistema deve interpretar expressões matemáticas respeitando a seguinte ordem geral de precedência:
  1. Expressões entre parênteses, respeitando o aninhamento.
  2. Funções matemáticas e operações de maior precedência, conforme a gramática definida.
  3. Multiplicação, divisão e resto.
  4. Adição e subtração.

  A associatividade e a precedência entre potenciação, sinais unários e funções matemáticas deverão ser definidas na gramática do interpretador.

- **RF10** - O sistema deve identificar argumentos de logaritmos que não sejam números reais positivos e informar ao usuário.
- **RF11** - O sistema deve identificar bases de logaritmos que não sejam números reais positivos diferentes de 1 e informar ao usuário.
- **RF12** - O sistema deve identificar raízes de números negativos com índice par e informar ao usuário.
- **RF13** - O sistema deve identificar operações de potenciação cujo resultado não pertença ao conjunto dos números reais e informar ao usuário.
- **RF14** - O sistema deve retornar restos não negativos nas operações de resto, respeitando a convenção euclidiana.
- **RF15** - O sistema deve identificar operações trigonométricas com argumentos fora de seus respectivos domínios e informar ao usuário.
- **RF16** - O sistema deve identificar expressões matemáticas inválidas ou operações não reconhecidas pelo interpretador e informar ao usuário.
- **RF17** - As variáveis devem armazenar exclusivamente valores numéricos reais.
- **RF18** - As variáveis podem ser sobrescritas.

## 5. Requisitos não funcionais

- **RNF01 — Desempenho:** O processamento de expressões matemáticas deve ocorrer em até 1 segundo para expressões de até 100 caracteres, considerando um ambiente de referência definido para os testes.
- **RNF02 — Limitação de entrada:** As expressões matemáticas devem possuir, no máximo, 100 caracteres.
- **RNF03 — Usabilidade:** As mensagens de erro devem identificar a posição do problema na expressão e apresentar uma explicação objetiva sobre sua causa.
- **RNF04 — Depuração:** A aplicação deve disponibilizar registros de execução e erros para auxiliar na identificação e depuração de problemas.

## 6. Funcionalidades futuras

As funcionalidades abaixo estão previstas como possíveis expansões do projeto, mas não fazem parte do escopo inicial:

- [ ] Implementar uma calculadora gráfica.
- [ ] Implementar um módulo de conversão de unidades.
- [ ] Implementar suporte a operações com números complexos.
- [ ] Implementar uma calculadora de derivadas e integrais.