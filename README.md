# Projeto de Teste de Carga com k6 e Kafka

Este projeto implementa um ambiente de teste de carga para um sistema de mensageria baseado em Kafka, utilizando o k6 para geração de carga e um processador de mensagens simples em Go.

## Arquitetura

A arquitetura é composta por quatro serviços principais, orquestrados com Docker Compose:

1.  **`load-tester`**: Um contêiner que utiliza uma imagem customizada do [k6](https://k6.io/) com a extensão [xk6-kafka](https://github.com/mostafa/xk6-kafka). Este serviço é responsável por:
    *   Produzir um grande volume de mensagens em um tópico do Kafka (`request`).
    *   Consumir as mensagens processadas de um tópico de resposta (`response`).
    *   Medir a latência de ponta a ponta (E2E) e gerar relatórios de performance.

2.  **`processor`**: Um serviço em Go que atua como um consumidor do tópico `request` e produtor no tópico `response`. Ele simula o processamento de uma mensagem, simplesmente repassando-a do tópico de entrada para o de saída.

3.  **`kafka`**: Uma instância do Apache Kafka, configurada para ser o broker de mensageria entre o `load-tester` e o `processor`.

4.  **`zookeeper`**: Uma instância do Zookeeper, que é uma dependência do Kafka para gerenciamento de cluster e configuração.

O fluxo de dados é o seguinte:
`load-tester` -> Tópico `request` -> `processor` -> Tópico `response` -> `load-tester`

## Tecnologias Envolvidas

*   **[k6](https://k6.io/)**: Ferramenta de teste de carga de código aberto.
*   **[Go](https://golang.org/)**: Linguagem de programação utilizada para construir o serviço de processamento de mensagens.
*   **[Apache Kafka](https://kafka.apache.org/)**: Plataforma de streaming de eventos distribuída.
*   **[Docker](https://www.docker.com/)** & **[Docker Compose](https://docs.docker.com/compose/)**: Para conteinerização e orquestração dos serviços.
*   **[Makefile](https://www.gnu.org/software/make/)**: Para automação de tarefas comuns de desenvolvimento e execução.

## Arquivos de Configuração e Implementação

### `docker-compose.yml`

Este arquivo é o coração da orquestração dos serviços. Ele define os quatro serviços (`load-tester`, `processor`, `kafka`, `zookeeper`), suas respectivas imagens Docker, configurações de ambiente, dependências, portas e redes.

*   O serviço `load-tester` é configurado para montar a pasta local `reports` no diretório `/load-tester/reports` do contêiner, permitindo que os relatórios de teste gerados pelo k6 sejam salvos diretamente na máquina host.
*   O comando `tail -f /dev/null` mantém o contêiner `load-tester` em execução para que os testes possam ser disparados manualmente.

### `Dockerfile` (load-tester)

O `Dockerfile` na pasta `load-tester` define como construir a imagem customizada do k6:

*   **Estágio 1 (`builder`)**:
    *   Utiliza uma imagem base do `golang:1.24-alpine`.
    *   Instala o `git`, que é uma dependência para o `xk6`.
    *   Instala o `xk6`, a ferramenta para construir versões customizadas do k6.
    *   Executa o comando `xk6 build` para compilar o k6 com a extensão `xk6-kafka`.
*   **Estágio 2 (Final)**:
    *   Utiliza uma imagem leve `alpine:latest`.
    *   Copia o binário do k6 customizado do estágio `builder`.
    *   Copia o `script.js` do teste para dentro do contêiner.
    *   Define o `ENTRYPOINT` para `k6`, permitindo que o contêiner seja executado como se fosse o próprio comando `k6`.

### `Dockerfile` (processor)

O `Dockerfile` na pasta `processor` é responsável por construir a imagem do serviço de processamento:

*   **Estágio 1 (`builder`)**:
    *   Utiliza uma imagem `golang:1.24-alpine`.
    *   Copia os arquivos de dependência (`go.mod`, `go.sum`) e o código-fonte (`main.go`).
    *   Compila a aplicação Go, gerando um binário estático.
*   **Estágio 2 (Final)**:
    *   Utiliza uma imagem `alpine:latest`.
    *   Copia o binário compilado do estágio `builder`.
    *   Define o `CMD` para executar o binário do processador quando o contêiner iniciar.

### `script.js` (load-tester)

Este é o script de teste do k6. Ele define a lógica do teste de carga:

*   Configura os brokers e tópicos do Kafka a partir de variáveis de ambiente.
*   Inicializa um `Writer` para enviar mensagens ao tópico `request` e um `Reader` para ler do tópico `response`.
*   As mensagens são codificadas em `base64` antes de serem enviadas, para garantir a compatibilidade com a extensão Kafka.
*   O cenário de teste (`single-batch-test`) envia um lote de 10.000 mensagens e depois aguarda o recebimento dessas mensagens no tópico de resposta.
*   Métricas customizadas, como `e2e_duration`, são utilizadas para medir o tempo total da operação.

### `main.go` (processor)

O código-fonte do serviço `processor`:

*   Estabelece conexão com o Kafka como um consumidor do `requestTopic` e um produtor para o `responseTopic`.
*   Entra em um loop infinito para ler mensagens do tópico de requisição.
*   Para cada mensagem recebida, ele a "processa" (neste caso, apenas a registra em log) e a reenvia para o tópico de resposta, mantendo a mesma chave para correlação.
*   Inclui tratamento de sinais para um desligamento gracioso (`graceful shutdown`), garantindo que as conexões com o Kafka sejam fechadas corretamente.

### `Makefile`

O `Makefile` automatiza os comandos mais comuns do ciclo de vida do projeto:

*   `build`: Reconstrói as imagens Docker de todos os serviços, utilizando `--no-cache` para garantir que as dependências sejam atualizadas.
*   `up`: Inicia todos os serviços em modo "detached" (`-d`).
*   `down`: Para e remove os contêineres, redes e volumes.
*   `logs`: Exibe os logs em tempo real do serviço `processor`.
*   `test`: O comando principal para a execução dos testes. Ele usa `docker-compose run` para iniciar um contêiner `load-tester` temporário, reconstrói a imagem (`--build`) para garantir que as últimas alterações no script sejam aplicadas, e executa o teste, salvando o resultado em `reports/summary.json`.
*   `clean`: Executa o `down` e remove todos os recursos do Docker associados ao projeto.
*   `all`: O comando padrão, que simplesmente executa `up`.
# go-k6-kafka
