# Hexagonal Architecture API

Este projeto é uma API de exemplo construída com Java 17, Spring Boot e Maven, seguindo o padrão de arquitetura hexagonal. O objetivo é demonstrar boas práticas de organização de código, separação de responsabilidades e flexibilidade para troca de tecnologias, especialmente de banco de dados.

## Perfis de Execução

O projeto utiliza perfis do Spring Boot para facilitar a troca de ambientes e bancos de dados:

- **test** (padrão): Usa H2 em memória (recomendado para testes e desenvolvimento rápido)
- **dev**: Usa MySQL (recomendado para desenvolvimento local, com Docker)

Por padrão, o perfil `test` está ativo (veja `application.yml`). Para trocar de perfil, mude a propriedade `spring.profiles.active`.

Acesse o console do H2 em: [http://localhost:8080/h2-console](http://localhost:8080/h2-console)

## Banco de Dados com Docker Compose

Para rodar o banco MySQL localmente, utilize o Docker Compose. O arquivo está em `docker/docker-compose.yml`.

### Subir o banco de dados

No terminal, navegue até a pasta `docker` e execute:

```
docker-compose up -d
```

Isso irá criar um container MySQL com as seguintes credenciais:
- Banco: `hexagonal_db`
- Usuário: `hexagonal_user`
- Senha: `hexagonal_pass`
- Porta: `3306`

### Parar o banco de dados

```
docker-compose down
```

### Remover o banco e os dados (volume)

```
docker-compose down -v
```

## Estrutura dos arquivos de configuração

- `application.yml`: configurações comuns e definição do perfil ativo (padrão: test)
- `application-dev.yml`: configurações para o perfil de desenvolvimento (MySQL)
- `application-test.yml`: configurações para o perfil de teste (H2)

## Requisitos
- Java 17+
- Maven 3.8+
- Docker (para rodar o banco MySQL localmente)

