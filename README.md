# 🚀 Projeto de Treinamento: Query Builder e Migrations

Este é um projeto de estudo focado em aprender e praticar conceitos de **Query Builder** e **Migrations** usando **Knex.js** com **SQLite** e **TypeScript**.

## 📋 Sobre o Projeto

Este projeto demonstra como implementar um sistema simples de cursos e módulos utilizando:
- **Knex.js** como Query Builder
- **Migrations** para controle de versão do banco de dados
- **SQLite** como banco de dados
- **Express.js** para API REST
- **TypeScript** para tipagem

## 🛠️ Tecnologias Utilizadas

- **Node.js** - Runtime JavaScript
- **TypeScript** - Superset JavaScript com tipagem
- **Express.js** - Framework web para Node.js
- **Knex.js** - Query Builder SQL
- **SQLite** - Banco de dados relacional
- **TSX** - Executor TypeScript para desenvolvimento

## 📁 Estrutura do Projeto

```
src/
├── database/
│   ├── knex.ts          # Configuração do Knex
│   ├── database.db      # Banco SQLite
│   ├── migrations/      # Arquivos de migração
│   └── seeds/           # Dados iniciais
├── server.ts            # Servidor Express
└── ...
```

## 🚀 Como Executar

### Pré-requisitos
- Node.js instalado
- npm ou yarn

### Instalação
```bash
# Clone o repositório
git clone <url-do-repositorio>

# Entre na pasta do projeto
cd fullstack-query-builder-template

# Instale as dependências
npm install
```

### Executando o Projeto
```bash
# Modo desenvolvimento (com hot reload)
npm run dev

# Executar comandos Knex
npm run knex
```

## 🗄️ Banco de Dados

### Migrations
O projeto inclui exemplos de migrations para criar e modificar tabelas:

1. **`create-courses.ts`** - Cria tabela de cursos
2. **`add-updated-courses.ts`** - Adiciona campo updated_at
3. **`create-courses-modules.ts`** - Cria tabela de módulos com relacionamento

### Comandos de Migração
```bash
# Executar todas as migrations
npm run knex migrate:latest

# Reverter última migration
npm run knex migrate:rollback

# Ver status das migrations
npm run knex migrate:status
```

### Seeds
```bash
# Executar seeds
npm run knex seed:run
```

## 🔌 API Endpoints

### Cursos
- `POST /courses` - Criar novo curso
- `GET /courses` - Listar todos os cursos
- `PUT /courses/:id` - Atualizar curso
- `DELETE /courses/:id` - Deletar curso

### Módulos
- `POST /modules` - Criar novo módulo
- `GET /modules` - Listar todos os módulos
- `DELETE /module/:id` - Deletar módulo

### Relacionamentos
- `GET /courses/:id/modules` - Listar módulos de um curso específico

## 💡 Conceitos Demonstrados

### Query Builder vs Raw SQL
O projeto mostra como usar tanto o Query Builder do Knex quanto SQL puro:

```typescript
// Query Builder (recomendado)
const courses = await knex("courses").select().orderBy("name", "desc")

// SQL puro (alternativa)
const courses = await knex.raw("SELECT * FROM courses")
```

### Relacionamentos
```typescript
// JOIN entre tabelas
const courses = await knex("courses")
  .select("courses.id AS course_id", "course_modules.id AS module_id")
  .join("course_modules", "courses.id", "course_modules.course_id")
```

### Migrations
```typescript
// Criar tabela
await knex.schema.createTable("courses", (table) => {
  table.increments("id").primary()
  table.text("name").notNullable()
  table.timestamp("created_at").defaultTo(knex.fn.now())
})

// Relacionamento
table.integer("course_id").notNullable().references("id").inTable("courses")
```

## 📚 Aprendizados

Este projeto demonstra:
- ✅ Configuração do Knex.js com TypeScript
- ✅ Criação e execução de migrations
- ✅ Uso do Query Builder para operações CRUD
- ✅ Relacionamentos entre tabelas
- ✅ Estrutura organizada de projeto Node.js
- ✅ API REST com Express

## 🔧 Configurações

### Knexfile
- Configurado para SQLite
- Migrations e seeds em TypeScript
- Foreign keys habilitadas
- Pool de conexões configurado

### TypeScript
- Configuração para Node.js
- Suporte a ES modules
- Tipagem para Express e Knex

## 📝 Próximos Passos

Para expandir o projeto, considere:
- Adicionar validação de dados
- Implementar autenticação
- Adicionar testes automatizados
- Criar documentação da API
- Implementar paginação
- Adicionar logs e monitoramento

## 👨‍💻 Autor

**Wendel** - Desenvolvedor Full Stack

---

⭐ Se este projeto foi útil, deixe uma estrela!
