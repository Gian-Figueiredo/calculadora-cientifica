# Registro de Decisões

Este diretório armazena as decisões relevantes tomadas durante o desenvolvimento do projeto, documentando seus contextos, justificativas e impactos. O objetivo é manter a rastreabilidade das escolhas realizadas e facilitar a compreensão de como elas influenciam a evolução da aplicação.

## 1. Template de decisão

Cada decisão deve possuir um identificador único e seguir o modelo abaixo:

```markdown
# DEC-XXX — Título da decisão

**Status:** Proposta | Aceita | Rejeitada | Substituída

### Contexto
Qual problema ou necessidade motivou a decisão?

### Decisão
O que foi escolhido?

### Justificativa
Por que essa alternativa foi escolhida?

### Impactos
Quais consequências essa decisão traz para o projeto?

### Alternativas consideradas
Quais outras soluções foram avaliadas? (Opcional)
```

**Convenções:**
- Cada decisão deve possuir um identificador sequencial (`DEC-001`, `DEC-002`...).
- O nome do arquivo deve seguir o padrão `DECXXX-titulo.md`.
- O identificador de uma decisão não deve ser reutilizado, mesmo que ela seja rejeitada ou substituída.
- Decisões substituídas devem manter seu registro original, permitindo consultar o histórico.

## 2. Explicação das seções

| Seção | Descrição |
|---|---|
| **Contexto** | Apresenta o problema, necessidade ou circunstância que motivou a decisão. |
| **Decisão** | Registra a solução ou abordagem escolhida. |
| **Justificativa** | Explica os motivos da escolha e os critérios considerados. |
| **Impactos** | Documenta as consequências positivas, negativas e limitações introduzidas pela decisão. |
| **Alternativas consideradas** | Apresenta outras soluções avaliadas e, quando relevante, os motivos de sua não adoção. |

As seções devem ser objetivas e conter informações suficientes para que outra pessoa compreenda a decisão sem precisar recuperar todo o contexto das discussões anteriores.

A seção de alternativas é opcional e pode ser omitida quando não houver outras soluções relevantes avaliadas.

## 3. Índice de decisões e status

Esta seção funciona como índice geral das decisões documentadas, permitindo identificar rapidamente suas situações atuais.

| ID | Decisão | Status | Arquivo |
|---|---|---|---|
| DEC-001 | Linguagem de programação | Proposta | [DEC-001-linguagem.md](DEC-001-linguagem.md) |
| DEC-002 | Arquitetura e organização | Proposta | [DEC-002-arquitetura.md](DEC-002-arquitetura.md) |
| DEC-003 | Adoção do uv como gerenciador de dependências | Proposta | [DEC-003-uv.md](DEC-003-uv.md)

### Definição dos status

- **Proposta:** decisão documentada, mas ainda não aprovada.
- **Aceita:** decisão aprovada e adotada no projeto.
- **Rejeitada:** alternativa avaliada, mas que não será adotada.
- **Substituída:** decisão anteriormente aceita que foi substituída por outra.

Quando uma decisão for substituída, seu registro deve indicar qual decisão assumiu seu lugar. Da mesma forma, a nova decisão deve referenciar a anterior quando houver relação direta.

## 4. Matriz de rastreabilidade

A matriz de rastreabilidade identifica as dependências entre decisões, permitindo compreender quais escolhas precisam ser consideradas antes de outras.

Uma decisão depende de outra quando sua definição, implementação ou validade está condicionada a uma decisão anterior.

| Decisão | Depende de | Relação |
|---|---|---|
| DEC-001 | — | Sem dependências |
| DEC-002 | — | Sem dependências |
| DEC-003 | DEC-001 | Dependência direta |

### Convenções

- **Sem dependências (`—`):** decisão independente.
- **Dependência direta:** a decisão utiliza uma definição estabelecida por outra.
- **Múltiplas dependências:** a decisão depende de duas ou mais decisões anteriores.

A matriz deve ser atualizada sempre que uma nova decisão criar, remover ou alterar uma dependência.

**Observação:** dependência não significa apenas relação temática. Duas decisões podem tratar do mesmo assunto sem que uma dependa da outra.

