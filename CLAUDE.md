# CLAUDE.md

## Projeto

Portfolio pessoal de Caio Adriano (Consultor). Aplicacao web fullstack construida com Laravel 12 + Vue 3 + Inertia.js.

## Stack

- **Backend**: PHP 8.2+, Laravel 12
- **Frontend**: Vue 3, Inertia.js 2, Tailwind CSS 4, Headless UI, Heroicons
- **Admin**: Filament v4 (painel em `/admin`)
- **Build**: Vite 7
- **Banco de dados**: SQLite (padrao), migracao via Eloquent
- **Autenticacao API**: Laravel Sanctum
- **SEO**: Spatie Laravel Sitemap

## Comandos

```bash
# Instalar dependencias
composer install
npm install

# Desenvolvimento (servidor + queue + vite em paralelo)
composer dev

# Ou individualmente:
php artisan serve          # servidor Laravel
npm run dev                # Vite dev server

# Migrations
php artisan migrate
php artisan migrate:fresh --seed

# Testes
php artisan test           # todos os testes
php artisan test --filter=NomeDoTeste  # teste especifico

# Lint / Formatacao
./vendor/bin/pint          # Laravel Pint (PHP CS Fixer)

# Build para producao
npm run build

# Gerar sitemap
php artisan sitemap:generate
```

## Estrutura do Projeto

```
app/
  Models/          # User, Project, Stack, Experience, Education, About
  Http/Controllers/  # AboutController, ProjectController, ContactController
  Filament/        # Painel admin (Resources, Pages, Schemas, Tables)
  Providers/       # Service providers (incl. Filament AdminPanelProvider)
resources/
  js/
    Pages/         # Vue pages: Home, About, Projects
    Layouts/       # AppLayout.vue
  css/             # Tailwind CSS (app.css)
  views/           # Blade templates (app.blade.php)
routes/
  web.php          # Rotas web (/, /sobre, /projetos, /validate-contact)
  api.php          # Rotas API (/projetos, /sobre, /experiencias, /educacao)
database/
  migrations/      # Migrações do banco
tests/
  Unit/            # Testes unitarios
  Feature/         # Testes de integracao
```

## Modelos e Relacoes

- **Project** belongsToMany **Stack** (pivot: `project_stacks`)
- **User** tem campo `is_admin` para acesso ao Filament
- **About** armazena `social_links` como JSON

## Convencoes

- Idioma da aplicacao: Portugues (pt)
- Commits em portugues
- Rotas web em portugues (`/sobre`, `/projetos`)
- Rotas API em portugues (`/experiencias`, `/educacao`)
- Usar Laravel Pint para formatacao PHP antes de commitar
- Componentes Vue em PascalCase, arquivos em PascalCase
- Usar Inertia para navegacao (sem recarregar pagina)

## Configuracao do Ambiente

- Copiar `.env.example` para `.env` e gerar chave: `php artisan key:generate`
- Banco padrao: SQLite (arquivo em `database/database.sqlite`)
- Testes usam SQLite in-memory
- Filament admin exige `is_admin = true` no usuario
- Em ambiente local, verificacao de email e desabilitada

## Observacoes

- Imagens de projetos e perfil sao armazenadas via filesystem local (`storage/app/public`)
- Executar `php artisan storage:link` para link simbolico do storage
- O campo `gallery` em Project e JSON (array de caminhos de imagem)
