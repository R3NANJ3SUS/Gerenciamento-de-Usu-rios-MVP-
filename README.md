# Gerenciamento-de-Usu-rios-MVP-
Gerenciamento de Usuários (MVP)
# API Connect - Gerenciamento de Usuários (MVP)

## 📌 Sobre o Projeto
A **API Connect** é uma interface RESTful desenvolvida como um MVP (Produto Mínimo Viável) para atender às necessidades de uma startup em fase de validação de mercado. O objetivo do sistema é fornecer uma solução simples, previsível e eficiente para o gerenciamento do ciclo de vida de usuários (CRUD: Criação, Leitura, Atualização e Deleção), permitindo a integração fluida com aplicações front-end e mobile.

---

## 🛠️ Tecnologias Utilizadas
* **Node.js** (Ambiente de execução JavaScript no servidor)
* **Express.js** (Microframework para rotas e middlewares HTTP)
* **Nodemon** (Ferramenta para recarregamento automático do servidor durante o desenvolvimento)
* **Git & GitHub** (Controle de versão e hospedagem de código)

---

## 📂 Estrutura do Projeto
```text
api-connect/
├── node_modules/
├── src/
│   ├── controllers/
│   │   └── userController.js    # Regras de negócio e persistência em memória
│   ├── data/
│   │   └── userData.js          # Estrutura base de dados mockados
│   ├── routes/
│   │   └── userRoutes.js        # Definição e mapeamento de rotas REST
│   └── app.js                   # Ponto de entrada da aplicação e servidor Express
├── .gitignore                   # Arquivos ignorados pelo Git
├── package.json                 # Manifesto do projeto e dependências
└── README.md                    # Documentação técnica da API


