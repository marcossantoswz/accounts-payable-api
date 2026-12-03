# Accounts Payable API

API REST para cadastro e consulta de clientes e contas, com recursos para validar informações de pagamentos e solicitar documentos fiscais ao SERPRO. O projeto utiliza Java e Spring Boot e organiza as responsabilidades em controllers, serviços, repositórios e modelos.

## Funcionalidades

- Cadastro, consulta, atualização e exclusão de clientes
- Cadastro e atualização de contas vinculadas a clientes
- Consulta de informações de pagamentos e cálculo da média dos valores consultados
- Verificação de multas e comparação de documentos
- Solicitação de comprovantes e relatórios fiscais em PDF
- Persistência com Spring Data JPA e banco H2
- Validação de dados de entrada
- Documentação interativa da API com SpringDoc OpenAPI

## Tecnologias

- Java 25
- Spring Boot 4.0.6
- Spring MVC e Spring Data JPA
- Bean Validation
- H2
- SpringDoc OpenAPI
- MapStruct e Lombok
- Maven Wrapper

## Requisitos

- JDK 25
- Acesso à internet para baixar as dependências Maven e chamar os serviços externos do SERPRO

O Maven Wrapper (`mvnw` e `mvnw.cmd`) está incluído no repositório, portanto não é necessário instalar o Maven separadamente.

## Executar localmente

Clone o repositório e entre na pasta do projeto:

```bash
git clone https://github.com/marcossantoswz/accounts-payable-api.git
cd accounts-payable-api
```

Inicie a aplicação com o Maven Wrapper:

```bash
# Linux ou macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

Por padrão, a aplicação Spring Boot inicia em `http://localhost:8080`.

Para executar os testes:

```bash
# Linux ou macOS
./mvnw test

# Windows
mvnw.cmd test
```

Para gerar o artefato compilado:

```bash
mvnw.cmd clean package
```

No Linux ou macOS, use `./mvnw clean package`.

## Banco de dados

A aplicação inclui H2 e habilita o console em:

```text
http://localhost:8080/h2-console
```

As configurações atuais do H2 estão associadas à configuração padrão do Spring Boot. Para alterar a URL JDBC, credenciais ou modo de persistência, configure as propriedades `spring.datasource.*` em `src/main/resources/application.properties` ou por variáveis de ambiente.

## Autenticação e configuração

O filtro de segurança espera um token no cabeçalho HTTP:

```http
Authorization: Bearer <token>
```

O valor aceito pelo filtro está atualmente definido diretamente no código. Antes de disponibilizar a API em qualquer ambiente compartilhado ou de produção, substitua essa configuração por um mecanismo seguro, como variável de ambiente ou secret manager.

As integrações com o SERPRO também devem ser configuradas com credenciais próprias e válidas. Não publique tokens, senhas ou outras credenciais no repositório. O projeto aponta para endpoints do ambiente de testes do SERPRO; confirme os endpoints, credenciais e permissões antes de uma integração real.

## Endpoints

As rotas abaixo são relativas à raiz `http://localhost:8080`. Exceto onde indicado, os endpoints estão sujeitos ao filtro de autenticação.

### Clientes

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/clientes` | Lista os clientes |
| `POST` | `/clientes` | Cadastra um cliente |
| `GET` | `/clientes/{cpf}` | Consulta um cliente pelo CPF |
| `PUT` | `/clientes/{cpfCnpj}` | Atualiza os dados do cliente |
| `PATCH` | `/clientes/{cpfCnpj}` | Atualiza parcialmente os dados do cliente |
| `DELETE` | `/clientes/{cpfCnpj}` | Exclui o cliente |

Exemplo de cadastro:

```http
POST /clientes
Content-Type: application/json
Authorization: Bearer <token>
```

```json
{
  "nome": "João Silva",
  "cpf": "12345678900",
  "endereco": "Rua Um",
  "idade": 30
}
```

### Contas

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/conta/{cpfCnpj}` | Cadastra uma conta para um cliente |
| `GET` | `/conta/{idConta}?idConta={idConta}` | Consulta uma conta pelo identificador |
| `PUT` | `/conta/{cpfCnpj}/{idConta}` | Atualiza uma conta |

O endpoint de consulta da conta recebe `idConta` como parâmetro de consulta no código atual, embora a rota também declare esse valor no caminho.

Exemplo de corpo para cadastro de conta:

```json
{
  "numeroDocumento": "DOC-12345",
  "valorTotal": 1250.75,
  "dataVencimento": "2026-12-30",
  "multa": 0.0,
  "status": "pendente"
}
```

### Pagamentos e documentos fiscais

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/pagamentos/{numDocumento}` | Verifica se há pagamentos com multa |
| `GET` | `/pagamentos/{numDocumento}/{numDocumentoEsperado}` | Compara o documento retornado com o esperado |
| `GET` | `/pagamentos/mediaDarfs/{numDocumento}` | Consulta a média dos valores retornados |
| `GET` | `/comprovanteFiscal/emitir/{cpfCnpj}/{numDocumento}` | Solicita um comprovante em PDF |
| `GET` | `/relatorio/emitir/{numDocumento}?protocoloRelatorio={protocolo}` | Solicita um relatório fiscal em PDF |

Os endpoints de pagamentos e documentos dependem da disponibilidade e das credenciais do SERPRO.

## Documentação da API

Com a aplicação em execução, a interface Swagger UI do SpringDoc fica disponível, por padrão, em:

```text
http://localhost:8080/swagger-ui/index.html
```

A especificação OpenAPI em JSON fica em:

```text
http://localhost:8080/v3/api-docs
```

## Estrutura do projeto

```text
src/
  main/
    java/serpro/valida/pagamentos/
      controller/    Endpoints REST e DTOs de entrada/saída
      model/         Entidades e modelos de resposta
      repository/    Persistência com Spring Data JPA
      security/      Configuração e filtro de autenticação
      service/       Regras de negócio e integração com SERPRO
    resources/
      application.properties
  test/
    java/            Testes unitários e de integração
```
