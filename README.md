# API de Tarefas (Spring Boot)

## Como rodar no IntelliJ (sem instalar Maven)
1. Abra o projeto pelo `pom.xml` e **Add as Maven Project**.
2. Abra o painel **Maven** (lado direito) → clique **Reload All Maven Projects**.
3. Em **Maven → Plugins → spring-boot**, dê **duplo clique** em `spring-boot:run`.
4. Aguarde aparecer no console: `Tomcat started on port(s): 8080)`.

## Endpoints
- `POST /tarefas` – cria tarefa
- `GET /tarefas` – lista tudo
- `GET /tarefas/{id}` – busca por id
- `PUT /tarefas/{id}` – atualiza
- `DELETE /tarefas/{id}` – remove

Formato JSON:
```json
{
  "nome": "Desenvolvimento da API",
  "dataEntrega": "12/12/2025",
  "responsavel": "Sofia 4748541"
}
```
