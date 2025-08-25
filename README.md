# Projeto-Cat-logo-de-Produtos
Projeto Catálogo de Produtos
📦 Catálogo de Produtos
O sistema permite gerenciar um catálogo de produtos através de uma interface web (Vue.js) integrada a uma API RESTful (Laravel) com banco de dados relacional.

🚀 Funcionalidades
Front-end (Vue.js)
 Listar todos os produtos do catálogo
 Criar novos produtos (nome, descrição, preço, etc.)
 Editar informações de produtos existentes
 Excluir produtos
 🔎 Diferencial: busca e filtros no catálogo
Back-end (Laravel)
API RESTful com os seguintes endpoints:
GET /api/products → listar produtos
POST /api/products → criar produto
PUT /api/products/{id} → atualizar produto
DELETE /api/products/{id} → excluir produto
🔒 Diferencial: autenticação para endpoints sensíveis - Pedente

Banco de Dados

Migrações configuradas para criar e manter a tabela de produtos
Suporte a MySQL (pode ser adaptado para PostgreSQL ou SQLite)

🛠️ Tecnologias Utilizadas
Front-end: Vue.js 3, Axios, Vue Router
Back-end: Laravel 10, PHP 8+
Banco de Dados: MySQL
Outros: Composer, NPM

⚙️ Como Rodar o Projeto
1️⃣ Clonar o repositório
git clone https://github.com/Christian-Alexandre/Projeto-Cat-logo-de-Produtos.git
cd Projeto-Cat-logo-de-Produtos

2️⃣ Configurar o Back-end (Laravel)
cd backend
cp .env.example .env
composer install
php artisan key:generate
php artisan migrate
php artisan serve
A API estará disponível em: http://127.0.0.1:8000

3️⃣ Configurar o Front-end (Vue.js)
cd frontend
npm install
npm run serve
O front estará disponível em: http://localhost:8080

🧪 Testes
Back-end:
php artisan test
Front-end:
npm run test

📌 Próximos Passos
Implementar autenticação JWT no back-end
Adicionar buscas e filtros avançados no front-end
Melhorar design da interface com UI frameworks (Bootstrap/Tailwind)

👤 Autor
Christian Alexandre
📧 Christian.alexandre@outlook.com.br
