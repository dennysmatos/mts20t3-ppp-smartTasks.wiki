# Test Charter, API Smart Tasks

**Baseado em Session-Based Test Management, John Bach, 2001**

---

## Informações da Sessão

| Data e Hora do Início | Testador      | Módulo          | Duração |
|------------------------|--------------|------------------|---------|
| 02 de maio de 2026 10:24 | Dennys Matos | API Smart Tasks | 45 min  |

---

## Charter 1, Validação de Mensagens de Erro e Resiliência

**Missão**

Explore os endpoints de gerenciamento de usuários e tarefas com entradas inválidas, tipos incorretos e cenários de erro, para avaliar se as mensagens retornadas são claras, acionáveis e aderentes ao padrão `ErrorResponse`.

**Objetivos**

- Validar padronização das mensagens de erro
- Verificar clareza e utilidade para o consumidor da API
- Garantir aderência ao contrato definido no Swagger
- Avaliar comportamento em cenários de falha

**Notas da Sessão**

- (I) Cadastro de usuário com senha menor que 6 caracteres foi corretamente bloqueado conforme `CreateUserRequest`
- (I) Validação de formato de e-mail funcionou conforme `format: email`
- (R) Mensagens genéricas em payloads malformados dificultam diagnóstico pelo frontend
- (I) Validação de `status` fora do enum retornou erro consistente

**Defeitos Encontrados**

- Inconsistência de idioma no campo `message`, alternando entre inglês e português
- `UpdateTaskRequest` permite valores nulos indevidos, quebrando regra de integridade
- Endpoint `/health` não segue padrão `ErrorResponse` em falhas

**Questões em Aberto**

- Erros de campos obrigatórios devem ser retornados em lote ou individualmente
- Existe validação de tamanho máximo não documentada no campo `title`
- Deve haver padronização única de idioma nas mensagens

---

## Charter 2, Integridade de Dados com Heurística CRUD

**Missão**

Explore os endpoints de usuários, autenticação e tarefas com foco nas operações de criar, ler, atualizar e deletar, para validar a integridade, consistência e previsibilidade dos dados ao longo do ciclo de vida das entidades.

**Objetivos**

- Garantir consistência entre operações CRUD
- Validar aderência aos schemas definidos no Swagger
- Identificar falhas de integridade e persistência
- Avaliar comportamento com dados inválidos, duplicados e estados intermediários

---

### Áreas de Exploração

**Create**

- Validar criação com dados válidos e inválidos
- Verificar campos obrigatórios e regras como `minLength` e `enum`
- Testar duplicidade de dados como e-mail
- Confirmar persistência correta

**Read**

- Validar listagem com paginação
- Confirmar consistência dos dados retornados
- Verificar isolamento por usuário autenticado
- Testar leitura de recursos inexistentes

**Update**

- Validar atualizações parciais e completas
- Garantir que campos não enviados não sejam alterados
- Verificar consistência entre regras de criação e atualização
- Testar comportamento com valores inválidos ou nulos

**Delete**

- Validar exclusão de recursos existentes
- Garantir que dados deletados não sejam retornados
- Testar idempotência
- Avaliar impacto em leituras subsequentes

**Consistência e Resiliência**

- Validar uso do padrão `ErrorResponse` em erros
- Avaliar clareza e padronização das mensagens
- Verificar integridade referencial entre entidades
- Testar comportamento em falhas simuladas

---

## Foco Principal

Garantir que todas as operações da API preservam integridade, consistência e previsibilidade dos dados, mantendo alinhamento com o contrato definido no Swagger.