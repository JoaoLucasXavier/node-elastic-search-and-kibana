# Node.js + Elasticsearch + Kibana

![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-4.6-3178C6?logo=typescript&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-8.1-005571?logo=elasticsearch&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-8.1-E8478B?logo=kibana&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

API REST em **Node.js + TypeScript + Express** integrada ao **Elasticsearch** para indexar e pesquisar dados, com o **Kibana** para explorar e visualizar os documentos indexados. Elasticsearch e Kibana sobem com **Docker Compose**.

O projeto inclui uma carga de **1.000 usuários fictícios** ([src/data/user.json](src/data/user.json)) que pode ser indexada por um endpoint, além de rotas para cadastro, listagem, busca por ID e busca *full-text* por qualquer campo.

## Arquitetura

```
┌──────────────┐  HTTP :3333   ┌──────────────────────┐   :9200   ┌────────────────┐   :5601   ┌─────────┐
│ Cliente REST │ ────────────► │ API Node.js/Express  │ ────────► │ Elasticsearch  │ ◄──────── │ Kibana  │
└──────────────┘               │ (TypeScript)         │           │ índice "users" │           └─────────┘
                               └──────────────────────┘           └────────────────┘
```

## Funcionalidades

- **Carga de dados em lote**: indexa os 1.000 usuários do arquivo JSON no índice `users`.
- **Cadastro de documentos** no Elasticsearch.
- **Listagem** dos documentos indexados.
- **Busca por ID** com *query string*.
- **Busca full-text dinâmica** por qualquer campo (`match` query), por exemplo `gender`, `first_name` ou `email`.
- **Visualização no Kibana** com Discover, Dashboards e Dev Tools.

## Estrutura

```
.
├── docker-compose.yml               # Elasticsearch 8.1.3 + Kibana 8.1.3
└── src
    ├── api/user.http                # Requisições de exemplo (VS Code REST Client)
    ├── app
    │   ├── controllers/UserController.ts
    │   ├── router/                  # Rotas /api/user
    │   └── services/UserService.ts  # Fonte dos dados de carga
    ├── data/user.json               # 1.000 usuários fictícios
    ├── libs/elastic-search-client/  # Client oficial @elastic/elasticsearch
    └── server/index.ts              # Bootstrap do Express (porta 3333)
```

## Endpoints

Base URL: `http://127.0.0.1:3333/api/user`

| Método | Rota                    | Descrição                                           |
| ------ | ----------------------- | --------------------------------------------------- |
| POST   | `/data-load`            | Indexa os 1.000 usuários de `user.json`             |
| POST   | `/`                     | Indexa um novo usuário                              |
| GET    | `/`                     | Lista os usuários indexados (até 1.000)             |
| GET    | `/:id`                  | Busca um usuário pelo `id`                          |
| GET    | `/query/:field/:value`  | Busca full-text por campo (ex.: `/query/gender/male`) |

Exemplo de cadastro:

```http
POST http://127.0.0.1:3333/api/user
Content-Type: application/json

{
  "id": "9b92chd3-8978-47dj-9f52-0662d81f2ea5",
  "first_name": "Shea",
  "last_name": "MacChaell",
  "email": "smacchaell0@squidoo.com",
  "gender": "Male",
  "ip_address": "254.136.168.243"
}
```

Mais exemplos em [src/api/user.http](src/api/user.http), que pode ser executado direto no VS Code com a extensão [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client).

## Como executar

### Pré-requisitos

- [Node.js 16+](https://nodejs.org/) e npm
- [Docker](https://docs.docker.com/get-docker/) e Docker Compose

### 1. Clonar e instalar as dependências

```bash
git clone https://github.com/JoaoLucasXavier/node-elastic-search-and-kibana.git
cd node-elastic-search-and-kibana
npm install
```

### 2. Subir o Elasticsearch e o Kibana

```bash
docker compose up -d
```

Aguarde alguns segundos até os serviços ficarem disponíveis:

- Elasticsearch: http://localhost:9200
- Kibana: http://localhost:5601

> No Linux, se o Elasticsearch não subir por falta de memória virtual, rode `sudo sysctl -w vm.max_map_count=262144`.

### 3. Iniciar a API

```bash
npm run dev
```

A API fica disponível em http://127.0.0.1:3333.

### 4. Carregar os dados

```bash
curl -X POST http://127.0.0.1:3333/api/user/data-load
```

### 5. Explorar no Kibana

1. Acesse http://localhost:5601.
2. Vá em **Stack Management > Data Views** e crie um data view para o índice `users`.
3. Use o **Discover** para pesquisar e filtrar os documentos, ou o **Dev Tools** para rodar queries direto no Elasticsearch.

## Próximos passos

- Implementar as rotas de atualização e exclusão (`PUT /:id`, `DELETE /:id` e `DELETE /`), que já estão mapeadas no router.
- Levar a configuração do Elasticsearch para variáveis de ambiente.
- Containerizar a API junto com os demais serviços.

## Tecnologias

- Node.js
- TypeScript
- Express
- Elasticsearch 8 (`@elastic/elasticsearch`)
- Kibana 8
- Docker / Docker Compose

## Autor

**João Lucas Xavier Gonçalves**, Desenvolvedor Full Stack

[LinkedIn](https://www.linkedin.com/in/joaolucasxaviergoncalves/) · [GitHub](https://github.com/JoaoLucasXavier)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
