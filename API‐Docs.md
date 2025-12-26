### 🔌 Página 3: Documentação da API (Endpoints)
*Mostra que você domina o conceito de contrato REST.*

**Título da Página:** `API-Docs`
**Conteúdo:**

```markdown
# Documentação da API REST 📡

O Backend expõe uma API RESTful rodando na porta `8080`. Todas as respostas são em formato JSON.

**Base URL:** `http://localhost:8080`

---

## Tarefas (Tasks)

### 1. Listar todas as tarefas
Retorna a lista completa de tarefas cadastradas.

* **Método:** `GET`
* **Rota:** `/tasks`
* **Exemplo de Resposta (200 OK):**

``` json
[
  {
    "id": 1,
    "title": "Estudar Java",
    "description": "Focar em Spring Boot",
    "completed": true
  },
  {
    "id": 2,
    "title": "Configurar CI/CD",
    "description": "Usar GitHub Actions",
    "completed": false
  }
]

2. Criar nova tarefa
Cadastra um novo item no banco de dados.

Método: POST

Rota: /tasks

Corpo da Requisição (JSON):

JSON

{
  "title": "Nova Tarefa",
  "description": "Descrição detalhada",
  "completed": false
}
Resposta (200 OK): Retorna o objeto criado com o id gerado.

3. Atualizar Tarefa
Utilizado para marcar como concluída ou editar textos.

Método: PUT

Rota: /tasks/{id}

Corpo da Requisição: O mesmo do POST.

4. Deletar Tarefa
Remove permanentemente uma tarefa.

Método: DELETE

Rota: /tasks/{id}

Resposta (200 OK): Sem conteúdo.