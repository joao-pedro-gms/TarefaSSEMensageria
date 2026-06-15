# Projeto SSE - Monitoramento de Sensores de Temperatura
**Aluno:** João Pedro Guimarães de Morais e Silva

Este projeto implementa a transmissão de dados de sensores de temperatura em tempo real utilizando a tecnologia **Server-Sent Events (SSE)** com Spring Boot e JavaScript.

## 🚀 Como Executar

1. **Pré-requisitos:**
   - Java 17 ou superior instalado.
   - Maven instalado.

2. **Passos para execução:**
   - Navegue até a pasta do projeto: `cd C:\Users\joaop\Documents\Tarefa_SSE`
   - Compile e execute a aplicação: `mvn spring-boot:run`
   - Abra o navegador e acesse: `http://localhost:8080/index.html`

## 🛠️ Detalhes Técnicos

### Endpoint SSE
- **URL:** `GET /sensores/stream`
- **Content-Type:** `text/event-stream`
- **Funcionamento:** O servidor mantém uma conexão aberta e envia eventos do tipo `temperatura` a cada 2 segundos para todos os clientes conectados.

### Componentes Principais
- `SseApplication`: Classe principal de entrada do Spring Boot.
- `AsyncConfig`: Configura o `ThreadPoolTaskExecutor` para processamento assíncrono do envio de eventos.
- `EventoService`: Gerencia a lista de `SseEmitter` ativos e realiza o broadcast dos eventos.
- `EventoController`: Endpoint que registra a conexão do cliente via `SseEmitter`.
- `SensorSimulador`: Gera leituras aleatórias para os sensores 'sala', 'server' e 'externo' a cada 2 segundos usando `@Scheduled`.
- `index.html`: Interface front-end que utiliza a API `EventSource` para receber e exibir os dados dinamicamente.

## 📊 Critérios Atendidos
- [x] Endpoint SSE funcional com campos id, event e data.
- [x] Simulação assíncrona com `@Async` e `ThreadPoolTaskExecutor`.
- [x] Front-end com atualização dinâmica de cards e indicador de status de conexão.
- [x] Documentação completa no README.md.
