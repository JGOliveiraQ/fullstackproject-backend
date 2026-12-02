<div align="center">

# API de Produtos

**API REST para CRUD de produtos, construída com Node.js, Express e Mongoose.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=for-the-badge&logo=mongoose&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

## Sobre

API REST de produtos com persistência em MongoDB. Foi criada para o exercício fullstack do catálogo de produtos e expõe operações completas de **criação, listagem, busca, atualização e exclusão**.

O frontend que consome esta API está em [fullstackproject-frontend](https://github.com/JGOliveiraQ/fullstackproject-frontend).

## Funcionalidades

- CRUD completo de produtos.
- Validação de campos obrigatórios e valores mínimos.
- Ordenação por data de criação (mais recentes primeiro).
- Respostas de erro padronizadas em JSON.
- CORS habilitado para consumo pelo frontend.
- Conexão com MongoDB local ou MongoDB Atlas.

## Stack

| Tecnologia | Uso |
|---|---|
| Node.js | Runtime |
| Express 4 | Servidor HTTP e rotas |
| Mongoose 8 | Modelagem e acesso ao MongoDB |
| MongoDB | Persistência |
| dotenv | Variáveis de ambiente |
| cors | Liberação de origem |
| nodemon | Desenvolvimento |

## Estrutura

```text
.
├── src/
│   ├── controllers/
│   │   ├── productController.js
│   │   └── userController.js
│   ├── models/
│   │   ├── Product.js
│   │   └── User.js
│   ├── routes/
│   │   ├── productRoutes.js
│   │   └── userRoutes.js
│   └── server.js
├── .env.example
├── package.json
└── README.md
```

> As rotas de produtos estão montadas em `/produtos`. O módulo de usuários existe no código, mas não está registrado no servidor principal.

## Como executar

### Pré-requisitos

- Node.js 18+
- MongoDB local ou uma instância no MongoDB Atlas

### Instalação

```bash
git clone https://github.com/JGOliveiraQ/fullstackproject-backend.git
cd fullstackproject-backend
npm install
cp .env.example .env
```

Configure o `.env`:

```env
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/crud_produtos
```

Para o Atlas, use a string de conexão fornecida pelo painel:

```env
MONGODB_URI=mongodb+srv://usuario:senha@cluster.mongodb.net/crud_produtos
```

### Executar

```bash
npm run dev
```

A API fica disponível em `http://localhost:3000`.

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/` | Verifica se a API está no ar |
| `GET` | `/produtos` | Lista todos os produtos |
| `GET` | `/produtos/:id` | Busca um produto por ID |
| `POST` | `/produtos` | Cria um produto |
| `PUT` | `/produtos/:id` | Atualiza um produto |
| `DELETE` | `/produtos/:id` | Exclui um produto |

### Modelo de produto

```json
{
  "nome": "Teclado mecânico",
  "categoria": "Periféricos",
  "preco": 249.9,
  "estoque": 12
}
```

| Campo | Tipo | Regras |
|---|---|---|
| `nome` | String | Obrigatório, com `trim` |
| `categoria` | String | Obrigatório, com `trim` |
| `preco` | Number | Obrigatório, maior ou igual a 0 |
| `estoque` | Number | Obrigatório, maior ou igual a 0, padrão `0` |

### Exemplos

**Criar produto**

```bash
curl -X POST http://localhost:3000/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome":"Teclado mecânico","categoria":"Periféricos","preco":249.90,"estoque":12}'
```

**Atualizar produto**

```bash
curl -X PUT http://localhost:3000/produtos/SEU_ID \
  -H "Content-Type: application/json" \
  -d '{"nome":"Teclado mecânico RGB","categoria":"Periféricos","preco":299.90,"estoque":10}'
```

**Excluir produto**

```bash
curl -X DELETE http://localhost:3000/produtos/SEU_ID
```

A exclusão retorna `204 No Content`.

## Tratamento de erros

Erros de validação e de recurso não encontrado retornam JSON no formato:

```json
{
  "mensagem": "Produto não encontrado"
}
```

## Deploy

O frontend do projeto está configurado para consumir uma instância no Render:

```text
https://fullstackproject-backend-ag5n.onrender.com/produtos
```

Para publicar sua própria instância, configure `MONGODB_URI` e `PORT` nas variáveis de ambiente do Render e use:

- **Build Command:** `npm install`
- **Start Command:** `npm start`

## Licença

Projeto acadêmico desenvolvido para fins de estudo.
