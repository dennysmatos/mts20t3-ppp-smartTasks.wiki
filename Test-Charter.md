# Test Charter, API Smart Tasks

Baseado em Session-Based Test Management, John Bach, 2001

---

## Informações da Sessão

| Campo                  | Valor             |
|-----------------------|------------------|
| Data e Hora           | 02/05/2026 10:24 |
| Testador              | Dennys Matos     |
| Módulo                | API Smart Tasks  |
| Duração               | 45 minutos       |

---

## Charter 1, Validação de Mensagens de Erro e Resiliência

### Missão

Explorar os endpoints de usuários e tarefas com entradas inválidas, tipos incorretos e cenários de erro para avaliar se as mensagens retornadas são claras, acionáveis e aderentes ao padrão `ErrorResponse`.

### Objetivos

- Validar padronização das mensagens de erro
- Verificar clareza e utilidade para o consumidor da API
- Garantir aderência ao contrato definido no Swagger
- Avaliar comportamento em cenários de falha

### Notas da Sessão

- (I) Senha com menos de 6 caracteres foi corretamente bloqueada conforme `CreateUserRequest`
- (I) Validação de formato de e-mail funcionou corretamente
- (R) Mensagens genéricas dificultam diagnóstico em payloads malformados
- (I) Validação de status fora do enum retornou erro consistente

Legenda  
(I) Informação  
(R) Risco

### Defeitos Encontrados

- Inconsistência de idioma no campo `message`
- `UpdateTaskRequest` permite valores nulos indevidos
- Endpoint `/health` não segue padrão `ErrorResponse`

### Questões em Aberto

- Erros devem ser retornados em lote ou individualmente
- Existe validação de tamanho máximo não documentada no campo `title`
- Deve haver padronização única de idioma nas mensagens

---

## Charter 2, Integridade de Dados com Heurística CRUD

### Contexto

| Campo        | Valor                         |
|--------------|------------------------------|
| Projeto      | Smart Tasks API              |
| Data         | 2026-05-02                   |
| Executor     | Dennys Matos                 |
| Duração      | Aproximadamente 2 horas      |
| Ambiente     | http://localhost:3099        |
| Versão       | Swagger /api-docs            |

---

### Missão

Explorar os endpoints de usuários, autenticação e tarefas com foco em criar, ler, atualizar e deletar, validando integridade e consistência dos dados.

---

### Resumo Executivo

| Dimensão                              | Status |
|--------------------------------------|--------|
| Schemas alinhados com Swagger        | OK     |
| Campos obrigatórios                  | OK     |
| Duplicidade de dados                 | OK     |
| Isolamento por usuário               | OK     |
| Integridade referencial              | OK     |
| Persistência                         | OK     |
| Content-Type ausente                 | BUG    |
| Consistência entre endpoints         | ALERTA |
| Idempotência do DELETE               | OBS    |

Bugs encontrados  
1 crítico  
1 inconsistência  
1 observação

---

### Cobertura de Testes

| Área                  | Endpoint            | Casos |
|----------------------|---------------------|-------|
| Create User          | POST /users         | TC01–TC12 |
| Auth Login           | POST /auth/login    | TC13–TC19 |
| Read User            | GET /users/me       | TC20–TC25 |
| Create Task          | POST /tasks         | TC26–TC36 |
| List Tasks           | GET /tasks          | TC37–TC52 |
| Read Task            | GET /tasks/:id      | TC53–TC56 |
| Update Task          | PATCH /tasks/:id    | TC57–TC69 |
| Delete Task          | DELETE /tasks/:id   | TC70–TC77 |
| Consistência         | Geral               | TC78–TC97 |

Total executado  
97 casos

---

### Principais Achados

#### Bug Crítico

Content-Type ausente gera erro 500 com vazamento de código interno

Impacto  
- Exposição de detalhes internos  
- Retorno incorreto de erro  
- Quebra de padrão da API  

---

#### Inconsistência

POST /users aceita campos extras enquanto outros endpoints rejeitam

Impacto  
- Comportamento inconsistente  
- Possível risco de segurança futura  

---

#### Observação

DELETE retorna 404 na segunda execução

Nota  
Comportamento aceitável, porém deve ser documentado

---

### Integridade do Ciclo CRUD

CREATE → READ → UPDATE → DELETE → READ

Resultado  
Todos os fluxos funcionam corretamente com persistência garantida

---

### Regras Validadas

#### Campos Imutáveis

| Campo      | Status |
|------------|--------|
| id         | OK     |
| userId     | OK     |
| createdAt  | OK     |
| updatedAt  | OK     |

---

#### Normalização de Dados

| Campo        | Regra             | Status |
|--------------|------------------|--------|
| Email        | lowercase + trim | OK     |
| Nome         | trim             | OK     |
| Title        | trim             | OK     |
| Description  | trim             | OK     |

---

#### Segurança

- Password nunca retornado
- Mensagens de login genéricas
- JWT sem dados sensíveis

---

#### Isolamento entre usuários

- Usuário acessa apenas seus dados
- Acesso indevido retorna 404
- Update e delete respeitam isolamento

---

### Conformidade com Swagger

| Schema              | Status |
|---------------------|--------|
| UserResponse        | OK     |
| LoginResponse       | OK     |
| TaskResponse        | OK     |
| TaskListResponse    | OK     |
| ErrorResponse       | OK     |

---

### Heurísticas Aplicadas

- CRUD completo
- Boundary values
- Goldilocks
- Consistência entre endpoints
- Isolamento entre usuários
- Validação de contrato Swagger

---

### Itens para Regressão

- Testar busca com acentuação
- Testar concorrência no armazenamento JSON
- Testar adulteração de JWT
- Testar corrupção de arquivos JSON
- Testar integridade após falhas

---

Documento gerado a partir da execução prática do Test Charter com foco em integridade de dados utilizando heurística CRUD.