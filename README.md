
# 📦 Catálogo de Produtos

## 📖 Resumo
O Catálogo de Produtos é um sistema web que permite o gerenciamento completo de produtos, oferecendo uma interface intuitiva desenvolvida em Vue.js 3 integrada a uma API RESTful em Laravel 10 com MySQL como banco de dados principal.

O projeto foi criado para ser escalável, moderno e modular, permitindo fácil manutenção, integração com outras aplicações e expansão futura (como autenticação, filtros avançados e melhorias de design).

---

## 🚀 Funcionalidades

### 🔹 Front-end (Vue.js)
- 📋 Listagem de produtos em tempo real
- ➕ Cadastro de novos produtos (nome, descrição, preço, etc.)
- ✏️ Edição de produtos existentes
- ❌ Exclusão de produtos
- 🔎 Busca e filtros inteligentes no catálogo (diferencial)

### 🔹 Back-end (Laravel)
API RESTful com endpoints para:
- GET /api/products → Listar produtos
- POST /api/products → Criar produto
- PUT /api/products/{id} → Atualizar produto
- DELETE /api/products/{id} → Excluir produto

🔒 Diferencial: autenticação planejada para endpoints sensíveis (JWT em desenvolvimento)

### 🔹 Banco de Dados
- Migrações automáticas para criação e manutenção da tabela 'products'
- Suporte a MySQL, com possibilidade de uso em PostgreSQL ou SQLite

---

## 🗄️ Banco de Dados

O sistema utiliza um banco de dados relacional para armazenar e gerenciar as informações dos produtos.

### 🔹 Estrutura Principal
- Tabela: 'products'
  - id → Identificador único (PK, auto incremento)
  - name → Nome do produto
  - description → Descrição detalhada
  - price → Preço do produto
  - created_at → Data de criação
  - updated_at → Data da última atualização

### 🔹 Migrações
- Totalmente configuradas no Laravel Migrations, permitindo:
  - Criação e atualização automática da tabela 'products'
  - Versionamento do esquema do banco
  - Portabilidade entre diferentes bancos relacionais

### 🔹 Suporte a SGBDs
- ✅ MySQL (padrão do projeto)
- ⚙️ Adaptável para PostgreSQL ou SQLite

---

## 🛠️ Tecnologias Utilizadas

### 🔹 Front-end
- Vue.js 3 → Framework progressivo para construção de interfaces reativas
- Vue Router → Gerenciamento de rotas SPA
- Axios → Cliente HTTP para consumo da API REST

### 🔹 Back-end
- Laravel 10 → Framework PHP moderno e robusto
- PHP 8+ → Linguagem base
- Artisan CLI → Ferramenta de automação do Laravel

### 🔹 Banco de Dados
- MySQL → Banco relacional padrão
- Migrations (Laravel) → Controle de versão do esquema do banco de dados
- Suporte opcional a PostgreSQL e SQLite

### 🔹 Ferramentas de Suporte
- Composer → Gerenciador de dependências PHP
- NPM → Gerenciador de pacotes JavaScript
- Git/GitHub → Versionamento e colaboração

---

## ⚙️ Como Rodar o Projeto

### 1️⃣ Clonar o repositório
```bash
git clone https://github.com/Christian-Alexandre/Projeto-Cat-logo-de-Produtos.git
cd Projeto-Cat-logo-de-Produtos
```

### 2️⃣ Configurar o Back-end (Laravel)
```bash
cd backend
cp .env.example .env
composer install
php artisan key:generate
php artisan migrate
php artisan serve
```
➡️ A API estará disponível em: http://127.0.0.1:8000

### 3️⃣ Configurar o Front-end (Vue.js)
```bash
cd frontend
npm install
npm run serve
```
➡️ O front estará disponível em: http://localhost:8080

### 4️⃣ Testes (opcional)
**Back-end (Laravel):**
```bash
php artisan test
```

**Front-end (Vue.js):**
```bash
npm run test
```

---

## 📌 Próximos Passos
- Implementar autenticação JWT no back-end
- Adicionar buscas e filtros avançados no front-end
- Melhorar design da interface com UI frameworks (Bootstrap/Tailwind)
- Criar Dockerfile e configuração de containers para deploy simplificado

---

## 👤 Autor
**Christian Alexandre**  
📧 Christian.alexandre@outlook.com.br
