# meuFilme.io

Aplicação full stack para organizar uma lista pessoal de filmes: o que você quer assistir, o que já assistiu e o que achou de cada um.

![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)

> Contexto: desafio técnico full stack de processo seletivo, desenvolvido em agosto de 2025.

## Sobre

Cada usuário tem a própria lista de filmes, protegida por autenticação JWT. A página inicial separa os filmes **para assistir** dos já assistidos (**histórico**). A lista completa permite cadastrar, editar, excluir e ver os detalhes de cada filme, com pôster, sinopse e uma opinião pessoal.

O backend é uma API REST em Laravel 12 com `tymon/jwt-auth`. As rotas de filmes passam pelo middleware `auth:api`, e todas as consultas são feitas a partir do usuário autenticado, então ninguém acessa a lista de outra pessoa. O frontend é uma SPA em React 19 com Vite, Redux Toolkit para o estado dos filmes, React Router com rotas protegidas e Axios. Banco, API e frontend sobem juntos com Docker Compose.

## Funcionalidades

- Cadastro e login com JWT
- Página inicial com os últimos filmes não assistidos e o histórico de assistidos
- CRUD de filmes: título, data de lançamento, gênero, sinopse, URL do pôster, status "assistido" e opinião
- Detalhes do filme
- Rotas protegidas no frontend e isolamento por usuário na API
- Seed com usuário e filmes de exemplo
- Testes unitários e de feature no backend (PHPUnit) e de componentes no frontend (Vitest + Testing Library)

## Demonstração

| Login | Cadastro |
|---|---|
| ![Login](docs/screenshots/01-login.png) | ![Cadastro](docs/screenshots/02-cadastro.png) |
| **Início: para assistir e histórico** | **Lista de filmes** |
| ![Início](docs/screenshots/03-inicio.png) | ![Lista de filmes](docs/screenshots/04-lista-filmes.png) |
| **Detalhes** | **Novo filme** |
| ![Detalhes do filme](docs/screenshots/05-detalhes-filme.png) | ![Novo filme](docs/screenshots/06-novo-filme.png) |

<img src="docs/screenshots/07-lista-celular.png" width="260" alt="Lista de filmes no celular">

Links do projeto: [documentação da API no Postman](https://documenter.getpostman.com/view/21411952/2sB3HgP2p9) · [protótipo no Figma](https://www.figma.com/design/gNLFJ0YAoBCgkI2O9fL9yP/meuFilme.io?node-id=0-1&p=f)

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Backend | PHP 8.2, Laravel 12, tymon/jwt-auth |
| Banco de dados | MySQL 8.0 |
| Frontend | React 19, Vite 7, Redux Toolkit, React Router 7, Axios |
| Testes | PHPUnit (Unit e Feature), Vitest, Testing Library, jsdom |
| Infraestrutura | Docker e Docker Compose |

## Endpoints da API

Base: `http://localhost:8000/api`

| Método | Rota | Descrição |
|---|---|---|
| POST | `/register` | cria usuário e retorna token |
| POST | `/login` | autentica e retorna token |
| GET | `/movies` | lista os filmes do usuário |
| POST | `/movies` | cadastra filme |
| GET | `/movies/{id}` | detalhes |
| PUT | `/movies/{id}` | atualiza |
| DELETE | `/movies/{id}` | remove |
| GET | `/movies/latest-unwatched` | últimos não assistidos |
| GET | `/movies/latest-watched` | últimos assistidos |

As rotas `/movies` exigem o cabeçalho `Authorization: Bearer <token>`.

## Estrutura do projeto

```
desafio-fullstack/
├── backend/
│   ├── Dockerfile              PHP 8.2 + extensões + Composer
│   └── src/                    aplicação Laravel
│       ├── app/Http/Controllers/   AuthController, MovieController
│       ├── app/Models/             User, Movie
│       ├── database/               migrations, factories e seeders
│       ├── routes/api.php
│       └── tests/                  Unit e Feature
├── frontend/
│   ├── Dockerfile              Node 20 + Vite dev server
│   └── src/
│       ├── pages/              Login, Register, Home, MoviesList, MovieForm, MovieDetails
│       ├── redux/              store e slice de filmes
│       ├── services/           clientes da API (auth e filmes)
│       └── ProtectedRoute/ ProtectedLayout/ navbar/
├── docs/screenshots/
└── docker-compose.yml          MySQL + API + frontend
```

## Como executar

### Pré-requisitos

- Docker e Docker Compose

### Subindo o ambiente

```bash
cp backend/src/.env.example backend/src/.env
docker compose up -d --build
```

Na primeira subida, o container da API roda `composer install` antes de iniciar o servidor. Depois, gere as chaves e prepare o banco:

```bash
docker compose exec app php artisan key:generate
docker compose exec app php artisan jwt:secret
docker compose exec app php artisan migrate --seed
```

| Serviço | Endereço |
|---|---|
| Frontend | http://localhost:3000 |
| API | http://localhost:8000/api |
| MySQL | localhost:3306 (banco `filmesdb`) |

Usuário de exemplo criado pelo seed: `jacto@jacto` / `jactoo`.

Para encerrar: `docker compose down` (use `-v` para apagar também os dados do banco).

### Variáveis de ambiente

O arquivo [`backend/src/.env.example`](backend/src/.env.example) já vem com os valores do banco definidos no `docker-compose.yml`, que servem apenas para desenvolvimento local. `APP_KEY` e `JWT_SECRET` ficam vazios e são gerados pelos comandos acima. O `.env` não é versionado.

### Testes

```bash
docker compose exec app php artisan test        # backend: 11 testes
docker compose exec frontend npx vitest run     # frontend: 18 testes
```

## Autor

**Eduardo Lázaro** — [GitHub](https://github.com/EduardoLazaroo) · [LinkedIn](https://www.linkedin.com/in/eduardo-lazaroo/)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
