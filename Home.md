# Smart Tasks API

Projeto de portfólio desenvolvido para a Mentoria em Testes de Software 2.0 do Julio de Lima, com foco em qualidade de software, testes de API e boas práticas de engenharia.

## Objetivo

Construir uma API REST realista para gerenciamento de tarefas com autenticação JWT, documentação Swagger e cobertura automatizada de testes de integração.

## Stack

- Node.js
- JavaScript
- Express
- Mocha
- Chai
- Supertest
- JWT
- Swagger
- Persistência em arquivo JSON

## Funcionalidades atuais

- cadastro de usuário com senha criptografada
- autenticação com JWT
- consulta do usuário autenticado em `GET /users/me`
- rotas protegidas por Bearer Token
- CRUD de tarefas
- filtros por status e busca textual
- ordenação e paginação na listagem de tarefas
- autorização baseada em ownership
- validação de payload
- documentação OpenAPI
- testes automatizados de integração
- pipeline CI com GitHub Actions

## Arquitetura

O projeto está organizado em camadas para separar responsabilidades e facilitar manutenção e testabilidade:

- `routes`: definição dos endpoints
- `controllers`: fluxo HTTP de entrada e saída
- `services`: regras de negócio
- `repositories`: persistência em JSON
- `middlewares`: autenticação, validação e tratamento de erro
- `utils`: helpers compartilhados

## Endpoints

### Health

- `GET /health`

### Users

- `POST /users`
- `GET /users/me`

### Authentication

- `POST /auth/login`

### Tasks

- `POST /tasks`
- `GET /tasks`
- `GET /tasks/:id`
- `PATCH /tasks/:id`
- `DELETE /tasks/:id`

## Documentação da API

Com a aplicação em execução:

- Swagger UI: `http://localhost:3000/docs`
- OpenAPI JSON: `http://localhost:3000/docs.json`

## Estratégia de testes

Os testes de integração atuais cobrem:

- cadastro de usuário
- autenticação válida e inválida
- consulta do perfil autenticado
- proteção de rotas por JWT
- criação, listagem, busca, atualização e exclusão de tarefas
- filtros, ordenação e paginação de tarefas
- cenários negativos com payload inválido
- acesso a recurso de outro usuário retornando `404`
- campos desconhecidos em payload retornando `400`
- JSON malformado retornando `400`
- rota inexistente retornando `404`

## 📋 Plano de Testes (Casos de Teste)

Os casos de teste abaixo foram mapeados para garantir a cobertura das regras de negócio e a resiliência da API.

### 1. Autenticação e Usuários
| ID | Cenário | Resultado Esperado |
|:---|:---|:---|
| CT-01 | Cadastro de novo usuário com dados válidos | Usuário criado com sucesso (201) |
| CT-02 | Cadastro de usuário com e-mail já existente | Erro de duplicidade (400) |
| CT-03 | Login com credenciais válidas | Retorno do Token JWT (200) |
| CT-04 | Login com senha incorreta ou e-mail inexistente | Erro de autenticação (401) |
| CT-05 | Acesso ao perfil (`/users/me`) com token válido | Dados do usuário logado (200) |
| CT-06 | Acesso ao perfil sem fornecer token | Erro de acesso negado (401) |

### 2. Gerenciamento de Tarefas (Tasks)
| ID | Cenário | Resultado Esperado |
|:---|:---|:---|
| CT-07 | Criação de tarefa com título e descrição | Tarefa criada e vinculada ao usuário (201) |
| CT-08 | Listagem de tarefas do usuário logado | Apenas as tarefas pertencentes ao dono do token (200) |
| CT-09 | Busca de tarefa específica por ID válido | Detalhes da tarefa retornados (200) |
| CT-10 | Atualização de status de uma tarefa (PATCH) | Status alterado com sucesso (200) |
| CT-11 | Exclusão de tarefa existente | Remoção física ou lógica da tarefa (204/200) |

### 3. Filtros, Busca e Paginação
| ID | Cenário | Resultado Esperado |
|:---|:---|:---|
| CT-12 | Listagem com filtro de status (ex: `completed`) | Apenas tarefas com o status solicitado (200) |
| CT-13 | Busca textual por termo no título | Tarefas que contenham o termo no título (200) |
| CT-14 | Paginação na listagem (`page` e `limit`) | Retorno limitado conforme parâmetros (200) |
| CT-15 | Ordenação de tarefas por data de criação | Lista ordenada conforme `sort` (200) |

### 4. Segurança e Negativos (Edge Cases)
| ID | Cenário | Resultado Esperado |
|:---|:---|:---|
| CT-16 | Tentar visualizar/editar tarefa de outro usuário | Erro de "Não encontrado" ou Proibido (404/403) |
| CT-17 | Envio de JSON malformado no corpo da requisição | Erro de Sintaxe (400) |
| CT-18 | Envio de campos não permitidos no payload | Filtro de campos ou erro de validação (400) |
| CT-19 | Tentar acessar rota inexistente | Retorno de Recurso não encontrado (404) |
| CT-20 | Tentar criar tarefa com título vazio | Erro de validação de campo obrigatório (400) |

---

## Como executar localmente

1. Instalar dependências:

```bash
npm install
```

2. Criar `.env` com base em `.env.example`

```env
PORT=3000
JWT_SECRET=replace-with-a-secure-secret
JWT_EXPIRES_IN=1h
```

3. Iniciar a aplicação:

```bash
npm run dev
```

4. Executar os testes:

```bash
npm test
```

## Observações

- A persistência em JSON foi escolhida para o MVP, priorizando foco em API e qualidade.
- O projeto não usa banco de dados nesta fase.
- A solução foi construída com histórico de commits e branches pensado para apresentação profissional no GitHub.
- O repositório possui pipeline de CI para execução automática da suíte de testes.
