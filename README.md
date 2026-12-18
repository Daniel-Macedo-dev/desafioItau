# desafioItau

API REST em Java e Spring Boot do desafio de estatísticas de transações. Ela guarda as transações em memória e calcula, sob demanda, as estatísticas das transações dos últimos 60 segundos.

## Stack

- Java 21
- Spring Boot 3.5.7 (Web)
- Lombok
- Maven (wrapper incluído)
- JUnit 5 e MockMvc (`spring-boot-starter-test`)

## Estrutura

O projeto Maven fica na pasta `transacoes/`.

```
transacoes/
├── pom.xml
└── src/
    ├── main/java/com/itau/transacoes/
    │   ├── TransacoesApplication.java
    │   ├── controller/               # TransacaoController
    │   ├── service/                  # TransacaoService (armazenamento e validação), EstatisticaService (cálculo)
    │   ├── dto/                      # TransacaoDTO, EstatisticaDTO
    │   ├── exceptions/               # exceções de validação e GlobalExceptionHandler
    │   └── infrastructure/entities/  # Transacao
    └── test/java/com/itau/transacoes/
        ├── TransacaoApiIntegrationTest.java
        └── TransacoesApplicationTests.java
```

## Como rodar

Requisito: JDK 21.

```bash
cd transacoes
./mvnw spring-boot:run        # Windows: .\mvnw.cmd spring-boot:run
```

A API sobe em `http://localhost:8080`. Para os testes:

```bash
cd transacoes
./mvnw test
```

## Endpoints

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/transacao` | Registra uma transação |
| `GET` | `/estatistica` | Estatísticas das transações dos últimos 60 segundos |
| `DELETE` | `/transacao` | Apaga todas as transações em memória |

Corpo do `POST /transacao`:

```json
{ "valor": 123.45, "dataHora": "2026-05-18T10:15:30.000-03:00" }
```

Respostas do `POST /transacao`, sempre sem corpo:

- `201`: transação registrada.
- `422`: `valor` ausente ou negativo, `dataHora` ausente ou no futuro.
- `400`: JSON malformado, data em formato inválido ou `valor` que não é número.

`GET /estatistica` devolve `sum`, `avg`, `max`, `min` e `count`. Sem transações na janela, todos os campos voltam zerados. `DELETE /transacao` responde `200`.

## Observações

- O armazenamento é uma lista em memória (`CopyOnWriteArrayList`). Reiniciar a aplicação apaga tudo.
- Não há banco de dados nem autenticação.

## Licença

MIT. Veja [LICENSE](LICENSE).
