# Relatório de Sessão: Validação de Mensagens de Erro e Resiliência

**Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)**

---

| Data e Hora do Início     | Nome do Testador | Módulo           |
|--------------------------|------------------|------------------|
| 02 de maio de 2026 10:24 | Dennys Matos     | API Smart Tasks  |

---

### **Test Charter**

**Explore** os endpoints de gerenciamento de tarefas e usuários **com** entradas de dados propositalmente inválidas e tipos de dados incorretos **para descobrir** se as mensagens de erro são claras, acionáveis e seguem o padrão `ErrorResponse` definido na documentação técnica.

**Tamanho da Sessão:** 45 minutos

---

### **Notas**

- **(I)** Ao testar o cadastro de usuários com uma senha de 3 caracteres, o sistema bloqueou a requisição respeitando o limite mínimo de 6 caracteres definido no schema `CreateUserRequest`.
- **(I)** O endpoint de login validou o formato de e-mail corretamente, retornando erro quando a estrutura da string não seguia o padrão `format: email`.
- **(R)** Em cenários de payload malformado, algumas mensagens foram genéricas. Se o detalhamento no array `errors` não for específico, o desenvolvedor do frontend terá dificuldade em identificar a causa da falha.
- **(I)** A tentativa de criar tarefas com um `status` fora dos valores permitidos (`pending`, `in_progress`, `done`) resultou em uma resposta de erro consistente com o esperado.

> **(*) Legenda:** (I)nformações ou (R)iscos

---

### **Defeitos**

- O campo `message` por vezes retorna "Validation error" em inglês, enquanto o exemplo no Swagger sugere "Erro de validação" em português, indicando falta de padronização nas traduções.
- Durante a atualização de tarefas no `UpdateTaskRequest`, a API aceitou valores nulos em campos que deveriam ser strings, gerando inconsistência com as regras de criação.
- O endpoint `/health` não utilizou a estrutura `ErrorResponse` ao falhar em uma dependência simulada, entregando um corpo de resposta vazio em vez do formato padronizado.

---

### **Perguntas**

- As mensagens de erro para campos obrigatórios ausentes deveriam listar todos os campos faltantes simultaneamente ou um por vez?
- Existe uma validação de tamanho máximo para o campo `title` da tarefa que não está devidamente refletida no `TaskRequest`?
- Deveríamos unificar o idioma de todas as mensagens de erro para manter a consistência absoluta com a documentação do Swagger?