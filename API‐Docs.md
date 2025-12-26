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