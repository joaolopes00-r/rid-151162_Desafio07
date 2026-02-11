# 🚀 Nest Users API

API RESTful desenvolvida com **NestJS**, **TypeORM** e **MySQL** para gerenciamento de usuários com autenticação via **JWT**.

---

## 📌 Objetivo

Construir uma API segura e escalável capaz de:

* Criar, listar, atualizar e remover usuários (**CRUD**)
* Criptografar senhas com **bcrypt**
* Autenticar usuários utilizando **JWT**
* Proteger rotas sensíveis com **Guards do NestJS**
* Persistir dados em banco **MySQL**

---

## 🛠️ Tecnologias Utilizadas

* **Node.js**
* **NestJS**
* **TypeORM**
* **MySQL**
* **Passport.js**
* **JWT (JSON Web Token)**
* **bcrypt**
* **TypeScript**

---

## 📂 Estrutura do Projeto

```
src/
 ├── auth/          → Módulo de autenticação (JWT)
 ├── users/         → CRUD de usuários
 ├── app.module.ts  → Configuração principal
 └── main.ts        → Bootstrap da aplicação
```

## ▶️ Executar o Projeto

```bash
npm run start:dev
```

API disponível em:

```
http://localhost:3000
```

---

## 🔐 Autenticação

A API utiliza **JWT Bearer Token**.

Fluxo:

1. Criar usuário
2. Fazer login
3. Receber token
4. Usar token nas rotas protegidas

---

### 📋 Listar Usuários (Protegida)

```
GET /users
Authorization: Bearer TOKEN
```

---

### ✏️ Atualizar Usuário

```
PUT /users/:id
Authorization: Bearer TOKEN
```

---

### ❌ Deletar Usuário

```
DELETE /users/:id
Authorization: Bearer TOKEN
```

---

## 🔒 Segurança Implementada

* Senhas criptografadas com **bcrypt**
* Proteção de rotas via **AuthGuard**
* Tokens com expiração
* Dados sensíveis não retornados na API

---





## 🎯 Resultado

API totalmente funcional com:

✔ CRUD completo
✔ Autenticação JWT
✔ Integração com MySQL
✔ Arquitetura modular NestJS
✔ Pronta para deploy

---

## 👨‍💻 Autor

Desenvolvido por **João Victor Lopes Rodrigues**
