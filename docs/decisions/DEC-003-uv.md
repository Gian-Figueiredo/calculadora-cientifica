# DEC-003 — Adoção do uv como gerenciador de dependências

**Status:** Proposta

### Contexto

É necessário definir uma ferramenta para gerenciar as dependências do projeto, controlar o ambiente de desenvolvimento e padronizar a instalação dos pacotes necessários para execução da aplicação.

A ferramenta deve facilitar a configuração do ambiente em diferentes computadores, garantir maior consistência entre as instalações e reduzir o tempo gasto na preparação do ambiente de desenvolvimento.

### Decisão

Adotar o **uv** como ferramenta principal para gerenciamento de dependências, ambientes virtuais e execução do projeto.

### Justificativa

O uv foi escolhido pelos seguintes motivos:

- **Familiaridade:** a equipe possui conhecimento prévio da ferramenta, reduzindo o tempo de adaptação.
- **Desempenho:** apresenta operações de instalação e resolução de dependências geralmente mais rápidas que as ferramentas tradicionais, como pip.
- **Gerenciamento integrado:** permite gerenciar versões do Python, ambientes virtuais, dependências e execução de comandos em uma única ferramenta.
- **Reprodutibilidade:** disponibiliza o arquivo de lock (`uv.lock`), permitindo reproduzir as versões resolvidas das dependências em diferentes ambientes.
- **Produtividade:** simplifica a configuração e manutenção do ambiente de desenvolvimento.

### Impactos

**Positivos:**
- Redução do tempo de instalação e resolução de dependências.
- Padronização do ambiente de desenvolvimento.
- Maior consistência entre diferentes instalações do projeto.
- Centralização do gerenciamento de dependências e ambientes virtuais.
- Facilidade para executar o projeto em computadores sem uma instalação prévia da versão específica do Python, utilizando os recursos de gerenciamento de versões do uv.

**Negativos:**
- Introdução de uma ferramenta adicional como requisito para o fluxo de desenvolvimento.
- Necessidade de familiarização com os comandos e convenções do uv.
- Dependência da disponibilidade da ferramenta nos ambientes utilizados para desenvolvimento e execução.

**Mitigações:**
- Documentar os comandos de instalação, configuração e execução no README.
- Manter o arquivo `uv.lock` versionado no repositório.
- Utilizar `uv sync` para sincronizar as dependências e `uv run` para executar a aplicação no ambiente gerenciado.

