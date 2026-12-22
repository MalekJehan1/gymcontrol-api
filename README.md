# 🏋️ GymControl API

API REST para gestão de academia: alunos, professores, exercícios e treinos, com autenticação JWT e controle de acesso por perfil.

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Knex](https://img.shields.io/badge/Knex.js-D26B38)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens)

## ✨ Funcionalidades

- 🔐 Cadastro, login e rota `/auth/me` com **JWT** e senhas com **bcrypt**
- 🛡️ Middlewares de permissão: **admin**, **professor** e usuário autenticado
- 👥 CRUD de alunos, professores e usuários
- 💪 CRUD de exercícios e treinos, com treinos ligados a exercícios
- 📋 Rota `/treinos/meus-treinos` para o aluno ver os próprios treinos
- 🗃️ Migrations e seeds com **Knex**, modelos com **Objection.js**

## 📚 Rotas principais

| Recurso | Base | Operações |
|---|---|---|
| Autenticação | `/auth` | `POST /register`, `POST /login`, `GET /me` |
| Usuários | `/usuarios` | listar, `PUT /update-me` |
| Alunos | `/alunos` | CRUD |
| Professores | `/professores` | CRUD |
| Exercícios | `/exercicios` | CRUD |
| Treinos | `/treinos` | CRUD, `GET /meus-treinos` |

## 🏗️ Estrutura

```
src/
├── controllers/   # Regras de cada recurso
├── middleware/    # auth, admin e professor
├── models/        # Modelos Objection.js
├── routes/        # Rotas Express
├── app.js         # Configuração do Express
└── server.js      # Inicialização
migrations/        # Tabelas do banco
seeds/             # Dados iniciais
```

## 🚀 Como rodar

```bash
npm install

# Crie um arquivo .env (não versionado):
# DATABASE_URL=postgresql://usuario:senha@localhost:5432/gymcontrol
# JWT_SECRET=uma-chave-forte
# JWT_EXPIRES_IN=15m
# PORT=3000

npm run migrate
npm run seed
npm run dev
```

O front-end está em [gymcontrol-web](https://github.com/MalekJehan1/gymcontrol-web).
