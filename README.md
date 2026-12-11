# Diário do Motorista

Aplicação web para controle da rotina de trabalho de motorista de aplicativo, desenvolvida em Laravel. Permite registrar os dias de trabalho e os gastos, com área autenticada e dashboard.

## Tecnologias

- PHP 8.2 com Laravel 12
- Laravel Breeze (autenticação: login, registro e recuperação de senha)
- Blade e Tailwind CSS (interface)
- Vite (build dos assets)
- Banco de dados relacional (migrations do Laravel)

## Funcionalidades

- Cadastro e login de usuários
- Registro de trabalho por data, com tela de detalhe do dia
- Registro de gastos
- Dashboard com a visão geral dos registros
- Edição de perfil do usuário

## Como executar

Pré-requisitos: PHP 8.2+, Composer e Node.js.

```bash
cd Diario-do-motorista-app
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run build
php artisan serve
```

Depois, acesse a aplicação no navegador, crie sua conta e comece a registrar.

## Autor

**Bruno Mota** — Desenvolvedor Full Stack Júnior

- GitHub: https://github.com/BrunoMotaBr
- Portfólio: https://bruno-mota-dev.vercel.app
