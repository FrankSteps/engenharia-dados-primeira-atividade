# Relatório de Desenvolvimento — Atividade 1 da Primeira Unidade

Este projeto foi desenvolvido como parte da primeira atividade avaliativa da disciplina de Engenharia de Dados. Seu objetivo é realizar a leitura e o processamento de um conjunto de dados de discentes de graduação, disponibilizado em formato CSV, utilizando a linguagem C.

O programa permite carregar os registros dos discentes em memória, exportar os dados processados para um arquivo de texto e consultar individualmente as informações de um discente por meio de sua matrícula.

## Árvore de diretórios

A organização do projeto segue a seguinte estrutura:

```text
engenharia-dados-primeira-atividade/
├── builds/                                             # Executáveis gerados durante a compilação
├── docs/                                               # Documentação e orientações da atividade
│   └── Engenharia_de_Dados_-_Atividade_1-1.pdf
├── input/                                              # Arquivos utilizados como entrada
│   └── dis-csv-discentes-de-graduacao-de-2026.csv
├── output/                                             # Arquivos gerados pelo programa
│   └── output.txt
├── src/                                                # Código-fonte
│   └── atividade-um.c
├── makefile                                            # Automação de compilação e execução
└── README.md                                           # Documentação do projeto
```

**Nota 1:** Mantenha a estrutura de diretórios prevista para o projeto. Alterações nos caminhos dos arquivos podem exigir modificações no Makefile.

**Nota 2:** Atualize este README sempre que houver alterações relevantes na organização ou no funcionamento do programa.

## Requisitos

Para compilar e executar o projeto, são necessários:

- Compilador GCC com suporte ao padrão C11.
- GNU Make.
- Sistema operacional compatível com as ferramentas utilizadas.

## Compilação e execução

A compilação e a execução são automatizadas por meio do Makefile, dispensando a necessidade de digitar manualmente os comandos do compilador.

### Compilação

Na raiz do projeto, execute:

```bash
make
```

Esse comando realiza a compilação do arquivo `src/atividade-um.c` e gera o executável em:

```text
builds/atividade
```

### Execução

Para compilar e executar o programa utilizando os arquivos definidos no Makefile:

```bash
make run
```

Durante a execução, o programa realiza as seguintes operações:

1. Abre o arquivo CSV localizado em `input/`.
2. Lê o cabeçalho e percorre os registros do arquivo.
3. Armazena os dados dos discentes em memória.
4. Exporta os registros processados para `output/output.txt`.
5. Permite consultar individualmente os discentes por meio de suas matrículas.

### Consulta de discentes

Após o processamento dos dados, o programa solicita a matrícula do discente que deseja consultar.

Exemplo:

```text
Total de alunos: 1000
Arquivo salvo com sucesso! Total de registros: 1000

Digite a matrícula do discente: 202600000001

DADOS DO DISCENTE:
Matrícula:           202600000001
Nome:                Nome do Discente
Ano de ingresso:     2026
...
```

Para encerrar o processo de consulta, digite:

```text
..
```

O programa também informa quando uma matrícula não é encontrada.

## Comandos disponíveis

O Makefile disponibiliza os seguintes comandos:

| Comando | Descrição |
|---|---|
| `make` | Compila o programa. |
| `make all` | Executa a compilação padrão. |
| `make run` | Compila e executa o programa. |
| `make clean` | Remove os arquivos gerados durante a compilação. |
| `make distclean` | Remove os arquivos de compilação e o arquivo de saída. |
| `make help` | Exibe a lista de comandos disponíveis. |

## Organização do código

O código-fonte está localizado em `src/atividade-um.c` e possui três procedimentos auxiliares, além da função principal.

### Estrutura `Registros`

Responsável por representar os dados de cada discente armazenado em memória.

Cada registro contém os seguintes atributos:

| Atributo | Informação armazenada |
|---|---|
| `matricula` | Identificação do discente. |
| `nome_discente` | Nome completo. |
| `ano_ingresso` | Ano de ingresso na instituição. |
| `periodo_ingresso` | Semestre de ingresso. |
| `tipo_discente` | Categoria do discente. |
| `status_discente` | Situação acadêmica. |
| `nivel_ensino` | Nível de ensino. |
| `nome_curso` | Curso do discente. |
| `modalidade_educacao` | Modalidade de ensino. |
| `nome_unidade` | Unidade acadêmica ou campus. |
| `nome_unidade_gestora` | Unidade gestora responsável. |

### Procedimentos

**`percorrer_linhas()`**

Realiza a leitura e o processamento das linhas do arquivo CSV, separando os campos e armazenando as informações nas estruturas `Registros`.

**`salvar()`**

Percorre os registros armazenados em memória e exporta as informações para um arquivo de texto, organizando os dados em colunas.

**`imprimir_discente()`**

Percorre os registros carregados e compara as matrículas para localizar o discente solicitado. Quando encontrado, apresenta suas informações no terminal.

### Função principal

A função `main()` coordena o funcionamento do programa, realizando a abertura dos arquivos, a alocação de memória, o processamento dos dados, a exportação dos registros e a interação com o usuário.

## Tecnologias utilizadas

- **Linguagem C:** implementação da lógica de processamento e manipulação dos registros.
- **GCC:** compilação do código-fonte.
- **GNU Make:** automatização dos processos de compilação e execução.
- **CSV:** formato do conjunto de dados utilizado como entrada.

## Uso de inteligência artificial

Durante o desenvolvimento deste projeto, a inteligência artificial foi utilizada como ferramenta auxiliar para revisão, correção ortográfica de comentários, organização, planejamento e esclarecimento de dúvidas.

A implementação, as decisões de desenvolvimento e a responsabilidade pelo código permanecem sob responsabilidade do desenvolvedor humano.


## Desenvolvedores

| [<img src="https://avatars.githubusercontent.com/u/177877856?v=4" width="115"><br><sub>@franksteps</sub>](https://github.com/franksteps) | [<img src="https://avatars.githubusercontent.com/u/242309158?v=4" width="115"><br><sub>@TheDevPedro</sub>](https://github.com/thedevpedro) | [<img src="https://avatars.githubusercontent.com/u/228128987?v=4" width="115"><br><sub>@lonlyz</sub>](https://github.com/lonlyz) |
| :---: | :---: | :---: |

Projeto desenvolvido para a disciplina de Engenharia de Dados.