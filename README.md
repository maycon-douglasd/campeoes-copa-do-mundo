# 🏆 Lista de Campeões da Copa do Mundo

<p align="center">
  <img src="copadomundo-front/assets/images/banner.png" alt="Banner do projeto Lista de Campeões da Copa do Mundo" width="100%">
</p>

<p align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel)

</p>

---

Aplicação Full Stack para consulta dos campeões da Copa do Mundo FIFA desde 1930, com busca por ano e seleção campeã.

O projeto conta com uma interface responsiva em HTML, CSS e JavaScript, integrada a uma API REST desenvolvida com Node.js e Express. Os dados são armazenados em PostgreSQL, utilizando o Supabase como serviço de banco de dados.

## 🚀 Demonstração

- **Frontend:** [https://campeoes-copa-do-mundo.vercel.app](https://campeoes-copa-do-mundo.vercel.app)
- **API:** [https://campeoes-copa-do-mundo-api.onrender.com/copas](https://campeoes-copa-do-mundo-api.onrender.com/copas)

## ✨ Funcionalidades

- Listagem dos campeões da Copa do Mundo desde 1930
- Busca por ano da competição
- Busca por seleção campeã
- Contador de resultados encontrados
- Mensagem informativa quando nenhum resultado é encontrado
- Integração com API REST
- Interface responsiva para diferentes dispositivos
- Armazenamento de dados em PostgreSQL

## 🛠 Tecnologias utilizadas

**Frontend**

- HTML5
- CSS3
- JavaScript (ES6)

**Backend**

- Node.js
- Express.js

**Banco de dados**

- PostgreSQL
- Supabase

**Hospedagem e deploy**

- Vercel — Frontend
- Render — Backend

## 📂 Estrutura do projeto

```text
copadomundo
│
├── copadomundo-api
│   ├── servico
│   ├── index.js
│   ├── package.json
│   └── .env.example
│
├── copadomundo-front
│   ├── assets
│   │   └── images
│   │       ├── banner.png
│   │       ├── desktop.png
│   │       └── mobile.png
│   │
│   ├── css
│   ├── index.html
│   └── script.js
│
└── README.md
```

## 🔗 Endpoints da API

| Método | Endpoint             | Descrição                |
| ------ | -------------------- | ------------------------ |
| GET    | `/copas`             | Lista todas as Copas     |
| GET    | `/copas?ano=2002`    | Busca por ano            |
| GET    | `/copas?time=Brasil` | Busca por seleção campeã |
| GET    | `/copas/1`           | Busca por ID             |

## ⚙️ Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/maycon-douglasd/campeoes-copa-do-mundo.git
```

### 2. Acesse a pasta do projeto

```bash
cd campeoes-copa-do-mundo
```

### 3. Configure o Backend

```bash
cd copadomundo-api
npm install
```

Configure a variável de ambiente `DATABASE_URL` com a string de conexão do PostgreSQL:

```env
DATABASE_URL=sua_string_de_conexao
```

Inicie o servidor:

```bash
npm start
```

O backend será iniciado em:

```text
http://localhost:9000
```

### 4. Execute o Frontend

Acesse a pasta `copadomundo-front` e abra o arquivo `index.html` utilizando a extensão Live Server do VS Code.

## 🗄️ Banco de dados

O projeto utiliza PostgreSQL hospedado no Supabase.

A conexão com o banco de dados é realizada por meio da variável de ambiente `DATABASE_URL`, mantendo as credenciais fora do código-fonte.

## 📚 Conhecimentos aplicados

- Desenvolvimento de interfaces com HTML e CSS
- Layout responsivo com Flexbox
- JavaScript ES6
- Consumo de APIs com Fetch API
- Programação assíncrona com Async/Await
- Desenvolvimento de API REST
- Node.js e Express
- Middlewares
- Integração com PostgreSQL
- Supabase
- Organização de aplicação Full Stack
- Deploy de frontend e backend
- Versionamento com Git e GitHub

## 🔮 Melhorias futuras

- Autenticação de usuários
- Histórico de pesquisas
- Estatísticas das seleções
- Filtro por continente
- Modo escuro (Dark Mode)
- Testes automatizados
- Docker
- CI/CD

## 👨‍💻 Autor

**Maycon Douglas Duarte de Sena**

Desenvolvedor Mobile Júnior | React Native | Expo | TypeScript | JavaScript | Firebase | APIs REST

- **GitHub:** [https://github.com/maycon-douglasd](https://github.com/maycon-douglasd)
- **LinkedIn:** [https://www.linkedin.com/in/maycon-douglasds/](https://www.linkedin.com/in/maycon-douglasds/)

---
