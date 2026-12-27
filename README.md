# Cadastro de clientes com Arquitetura Hexagonal

Aplicação de estudo que expõe operações de cadastro de clientes por HTTP e organiza o domínio em torno de portas e adaptadores. O projeto inclui persistência em MongoDB, integração com um serviço de endereços e consumo de mensagens.

**Java 17 · Spring Boot 2.7.4 · Gradle · MongoDB · Kafka · OpenFeign · MapStruct · ArchUnit**

## Como ler o código

O projeto Gradle está em [hexagonal](hexagonal/). A partir do [pacote principal](hexagonal/src/main/java/com/doug/hexagonal/), acompanhe uma requisição nesta ordem:

| Pacote | Papel |
| --- | --- |
| `adapters.in.controller` | Recebe a requisição, valida os dados e monta a resposta HTTP |
| `adapters.in.consumer` | Recebe mensagens como outra entrada para a aplicação |
| `application.ports.in` | Define as operações oferecidas pela aplicação |
| `application.core` | Concentra o domínio e os casos de uso |
| `application.ports.out` | Declara contratos que o núcleo precisa do exterior |
| `adapters.out` | Implementa a comunicação com recursos externos |
| `config` | Conecta implementações e casos de uso |

```mermaid
flowchart TD
    HTTP[Controller REST] --> IN[Porta de entrada]
    MSG[Consumidor] --> IN
    UC[Caso de uso] -. Implementa .-> IN
    UC --> OUT[Porta de saída]
    AD[Adaptador externo] -. Implementa .-> OUT
```

As setas representam dependências de código. O caso de uso conhece o contrato de saída e a configuração fornece a implementação concreta.

## Ambiente local

Com JDK 17 e Docker Compose disponíveis, execute a partir da raiz:

```bash
cd hexagonal
docker compose -f docker-local/docker-compose.yml up -d
docker compose -f docker-local/docker-compose.yml ps
sh gradlew bootRun
```

No Windows, substitua o último comando por `.\gradlew.bat bootRun`.

| Componente | Porta |
| --- | --- |
| API de clientes | 8081 |
| MongoDB / Mongo Express | 27017 / 8083 |
| Kafka / ZooKeeper / Kafdrop | 9092 / 2181 / 9000 |

**Dependência externa.** O [application.yml](hexagonal/src/main/resources/application.yml) aponta `doug.client.address.url` para `http://localhost:8082/addresses`. O [Compose](hexagonal/docker-local/docker-compose.yml) não inicia esse serviço. Para operações que consultam endereços, disponibilize uma API compatível ou ajuste `DOUG_CLIENT_ADDRESS_URL`. Confira também as credenciais do MongoDB e o banco `hexagonal`.

## API de clientes

A classe [CustomerController](hexagonal/src/main/java/com/doug/hexagonal/adapters/in/controller/CustomerController.java) expõe as seguintes operações:

| Método | Caminho | Finalidade |
| --- | --- | --- |
| POST | `/api/v1/customers` | Cadastrar |
| GET | `/api/v1/customers/{id}` | Buscar pelo identificador |
| PUT | `/api/v1/customers/{id}` | Atualizar |
| DELETE | `/api/v1/customers/{id}` | Excluir |

### Exemplo de cadastro

Envie o JSON abaixo por `POST /api/v1/customers` com `Content-Type: application/json`. Os três campos de [CustomerRequest](hexagonal/src/main/java/com/doug/hexagonal/adapters/in/controller/request/CustomerRequest.java) são obrigatórios e não podem ficar em branco.

```json
{
  "name": "Ana Exemplo",
  "cpf": "00000000000",
  "zipCode": "01001000"
}
```

O [caso de uso de cadastro](hexagonal/src/main/java/com/doug/hexagonal/application/core/usecase/InsertCustomerUseCase.java) consulta o endereço, associa o resultado ao cliente, persiste o cadastro e envia o CPF para validação. Para testar com esse CEP, a API de endereços deve atender `GET /addresses/01001000` e fornecer `street`, `city` e `state`.

O POST bem-sucedido devolve **HTTP 200 sem corpo**. Obtenha o identificador do documento salvo no banco `hexagonal` e substitua `ID_DO_CLIENTE` na consulta. O GET retorna os dados do cliente. PUT e DELETE retornam HTTP 204 em caso de sucesso.

```bash
curl -i http://localhost:8081/api/v1/customers/ID_DO_CLIENTE
```

## Verificações de arquitetura

Na pasta `hexagonal`, rode `sh gradlew test` ou `.\gradlew.bat test`. Os [testes ArchUnit](hexagonal/src/test/java/com/doug/hexagonal/architecture/) verificam dependências e convenções de nomes.

Se houver erro de camada desconhecida, confira `LayeredArchitectureTest`. A declaração do pacote `application.ports.out` repete o nome `PortsIn`, enquanto uma das restrições usa `PortsOut`.

Ao concluir, encerre a aplicação e execute `docker compose -f docker-local/docker-compose.yml down` na pasta `hexagonal`.
