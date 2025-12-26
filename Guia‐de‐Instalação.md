# Guia de Instalação e Execução ⚙️

Siga estes passos para configurar o ambiente de desenvolvimento local.

## Pré-requisitos
* **Java JDK 17** (Recomendado: Eclipse Temurin).
* **Node.js 18 (LTS)**.
* **Git**.
* Celular com app **Expo Go** instalado (Android/iOS) ou Emulador configurado.

---

## 1. Backend (Java/Spring Boot)
O coração do sistema. Deve ser o primeiro a ser iniciado.

```bash
cd backend
# O comando abaixo baixa as dependências e roda o servidor
./mvnw spring-boot:run
```
- Sucesso: O servidor iniciará na porta `8080`.

- Banco de Dados: Acesse o console do H2 em http://localhost:8080/h2-console (JDBC URL: `jdbc:h2:mem:testdb`).
