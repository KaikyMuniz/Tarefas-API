Tarefas API RESTful

API RESTful de gerenciamento de tarefas, construída com Spring Boot, Spring Data JPA e H2. Permite criar, listar, atualizar e deletar tarefas de forma simples e rápida.

📝 Descrição do Projeto

Este projeto foi desenvolvido como parte de um trabalho acadêmico e tem como objetivo demonstrar conhecimentos em:

Desenvolvimento de API REST com Spring Boot.

Persistência de dados usando JPA (H2 ou MySQL).

Validação de dados com jakarta.validation.

Estruturação de endpoints REST seguindo boas práticas.

O modelo Tarefa possui os seguintes campos obrigatórios:

nome (String) – nome da tarefa.

descricao (String) – descrição da tarefa.

responsavel (String) – pessoa responsável pela tarefa.

dataEntrega (LocalDate) – data de entrega da tarefa.

concluida (boolean) – indica se a tarefa foi concluída.

🚀 Tecnologias Utilizadas

Java 17

Spring Boot 3.3.2

Spring Data JPA

H2 Database (ou MySQL, se configurado)

Maven

Postman (para testes)

⚡ Funcionalidades

Criar novas tarefas

Listar todas as tarefas

Buscar tarefa por ID

Atualizar tarefa existente

Deletar tarefa

Validação de campos obrigatórios

📦 Como Rodar o Projeto
Pré-requisitos

Java 17 instalado

Maven instalado

IDE de sua preferência (IntelliJ, VS Code, Eclipse, etc.)

🔹 Testando a API

No Postman, você pode criar uma tarefa com o seguinte JSON:

{
  "nome": "Comprar um livro",
  "descricao": "Ir na livraria comprar um livro",
  "responsavel": "Kaiky",
  "dataEntrega": "2025-09-10",
  "concluida": false
}