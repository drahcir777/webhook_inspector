# Desafio Fullstack - Webhook Inspector

Sistema fullstack para inspeção e monitoramento de webhooks, construído com tecnologias modernas e eficientes.

## 📋 Sobre o Projeto

Este projeto é uma aplicação fullstack que permite inspecionar e monitorar webhooks em tempo real. É composto por uma API RESTful robusta e uma interface web moderna.

## 🚀 Tecnologias Utilizadas

### Backend (API)
- **Node.js** - Runtime JavaScript
- **TypeScript** - Tipagem estática
- **Fastify** - Framework web de alta performance
- **Drizzle ORM** - ORM moderno e type-safe
- **PostgreSQL** - Banco de dados relacional
- **Zod** - Validação de schemas
- **Docker** - Containerização do banco de dados
- **Swagger/Scalar** - Documentação automática da API

### Frontend (Web)
- **React 19** - Biblioteca para interfaces de usuário
- **TypeScript** - Tipagem estática
- **Vite** - Build tool e dev server ultrarrápido

### Ferramentas de Desenvolvimento
- **pnpm** - Gerenciador de pacotes eficiente
- **Biome** - Linter e formatador de código
- **tsx** - Execução de TypeScript em desenvolvimento

## 📦 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- [Node.js](https://nodejs.org/) (versão 18 ou superior)
- [pnpm](https://pnpm.io/) (versão 10.24.0 ou superior)
- [Docker](https://www.docker.com/) (para o banco de dados)

## 🔧 Instalação

1. **Clone o repositório:**
```bash
git clone <url-do-repositorio>
cd desafio-fullstack
```

2. **Instale as dependências do workspace:**
```bash
pnpm install
```

3. **Configure as variáveis de ambiente:**

Crie um arquivo `.env` na pasta `api/` com as seguintes variáveis:
```env
PORT=3333
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/webhooks
```

4. **Inicie o banco de dados:**
```bash
cd api
docker compose up -d
```

5. **Execute as migrações do banco de dados:**
```bash
cd api
pnpm db:generate
pnpm db:migrate
```

## 🎮 Como Usar

### Iniciar a API
```bash
cd api
pnpm dev
```

A API estará disponível em:
- **Servidor**: http://localhost:3333
- **Documentação**: http://localhost:3333/docs

### Iniciar o Frontend
```bash
cd web
pnpm dev
```

O frontend estará disponível em: http://localhost:5173

## 📚 Scripts Disponíveis

### API
- `pnpm dev` - Inicia o servidor em modo desenvolvimento com hot reload
- `pnpm start` - Inicia o servidor em modo produção
- `pnpm format` - Formata o código usando Biome
- `pnpm db:generate` - Gera as migrações do banco de dados
- `pnpm db:migrate` - Executa as migrações no banco de dados
- `pnpm db:studio` - Abre o Drizzle Studio para visualizar o banco

### Web
- `pnpm dev` - Inicia o servidor de desenvolvimento
- `pnpm build` - Cria o build de produção
- `pnpm preview` - Visualiza o build de produção localmente

## 🏗️ Estrutura do Projeto

```
desafio-fullstack/
├── api/                    # Backend da aplicação
│   ├── src/
│   │   ├── db/            # Configuração do banco de dados
│   │   ├── routes/        # Rotas da API
│   │   ├── env.ts         # Validação de variáveis de ambiente
│   │   └── server.ts      # Configuração do servidor Fastify
│   ├── docker-compose.yml # Configuração do PostgreSQL
│   └── package.json
│
├── web/                   # Frontend da aplicação
│   ├── src/
│   │   ├── app.tsx       # Componente principal
│   │   └── main.tsx      # Entry point
│   └── package.json
│
├── package.json           # Workspace principal
└── pnpm-workspace.yaml    # Configuração do workspace
```

## 🔍 API Endpoints

A documentação completa da API está disponível em `/docs` quando o servidor estiver rodando.

### Principais endpoints:
- `GET /webhooks` - Lista todos os webhooks

## 🐳 Docker

O projeto utiliza Docker para o banco de dados PostgreSQL:

```bash
# Iniciar o container
docker compose up -d

# Parar o container
docker compose down

# Ver logs
docker compose logs -f
```

## 🛠️ Desenvolvimento

### Formatação de Código
Este projeto utiliza Biome para formatação e linting. Para formatar o código:
```bash
cd api
pnpm format
```

### Banco de Dados
Para visualizar e gerenciar o banco de dados:
```bash
cd api
pnpm db:studio
```

## 📝 Licença

ISC

## 👨‍💻 Autor

Richard Freire
