# Estratégia de Testes

## Objetivo

Garantir que a API entregue um comportamento consistente, seguro e previsível, tanto do ponto de vista de contrato (OpenAPI) quanto de regras de negócio.

## Ferramentas Utilizadas

* **Mocha:** Framework de testes para estruturar a execução.
* **Chai:** Biblioteca de asserções (assertions) para validar os resultados.
* **Supertest:** Ferramenta para testar endpoints HTTP de forma programática.

## Tipo de Teste Atual

O projeto foca primariamente em **testes de integração de API**. Isso significa que a aplicação é testada através de seus pontos de entrada HTTP, garantindo que a comunicação entre as camadas (rotas, controllers, services e repositórios) esteja funcionando corretamente.

---

## Cobertura de Testes

### Usuários
* [x] Criação de conta com sucesso.
* [x] Impedimento de e-mail duplicado.
* [x] Validação de senha inválida.

### Autenticação
* [x] Login realizado com sucesso.
* [x] Bloqueio por senha incorreta.
* [x] Bloqueio por e-mail não cadastrado.
* [x] Validação de payload (corpo da requisição) inválido.
* [x] Consulta de dados do usuário autenticado (`/me`).

### Tarefas (Tasks)
* [x] Criação de tarefas com sucesso.
* [x] Listagem restrita apenas às tarefas do usuário autenticado.
* [x] Filtros por `status`.
* [x] Busca textual por `title` (título) e `description` (descrição).
* [x] Ordenação por `createdAt`, `updatedAt` e `title`.
* [x] Paginação funcional com parâmetros `page` e `limit`.
* [x] Busca de tarefa específica por ID.
* [x] Atualização parcial de dados.
* [x] Exclusão de tarefas.
* [x] Tratamento de Token de autenticação ausente ou inválido.
* [x] Validação de status inválido.
* [x] Bloqueio de `PATCH` com payload vazio.
* [x] Bloqueio de campos desconhecidos no corpo da requisição.
* [x] Tratamento de recurso inexistente.
* [x] **Segurança:** Bloqueio de acesso a recursos pertencentes a outros usuários.

### Tratamento Global de Erros
* [x] Resposta para rotas inexistentes (404).
* [x] Resposta para JSON malformado na requisição (400).

---

## Decisões de Arquitetura de Testes

> [!IMPORTANT]
> Algumas decisões foram tomadas para elevar o nível de segurança e robustez da API:

* **Autenticação:** Qualquer falha de credenciais retorna o status `401 Unauthorized`.
* **Privacidade:** Se um usuário tentar acessar ou manipular uma tarefa que pertence a outro usuário, a API retornará `404 Not Found` em vez de `403 Forbidden`. Isso evita a **enumeração de recursos**, impedindo que um atacante saiba se um ID específico existe no banco.
* **Rigidez de Contrato:** O envio de campos desconhecidos ou queries inválidas resulta em `400 Bad Request`.
* **Validação de Atualização:** O método `PATCH` exige que ao menos um campo válido seja enviado para processar a alteração.

---

## Próximos Incrementos Sugeridos

1.  **Concorrência:** Testes para cenários de escrita simultânea na persistência em arquivos JSON.
2.  **Contrato:** Validar se a resposta da API condiz exatamente com o definido no arquivo `swagger.json`.
3.  **Casos de Borda:** Aprofundar os testes de `users` e `auth` (ex: caracteres especiais, limites de tamanho de string).
4.  **Automação:** Monitorar os tempos de execução dos workflows no GitHub Actions para otimizar o feedback do CI.