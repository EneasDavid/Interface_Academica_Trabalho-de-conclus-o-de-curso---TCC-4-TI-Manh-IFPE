# Interface Acadêmica — TCC do IFPE

Projeto de conclusão de curso desenvolvido no IFPE para uma interface de gestão acadêmica. A aplicação reúne fluxos de administração, professores e estudantes, utilizando PHP/Laravel, rotas e controllers organizados por perfil, modelos relacionais e views HTML.

## Funcionalidades evidenciadas nas rotas

| Perfil | Fluxos |
| --- | --- |
| Administrador | Cadastro, listagem e edição de alunos/professores, horários, turmas, matérias, acervo e empréstimos |
| Estudante | Calendário acadêmico, boletim, acervo, empréstimo e solicitação de documentos |
| Professor | Gestão das turmas, chamada e inserção de notas |

## Contexto técnico

- Arquitetura MVC com Laravel: rotas, controllers, models e views.
- Autenticação e controle de acesso por fluxos de usuário.
- Banco de dados relacional, migrações e modelo SQL em `modeloDoBd.sql`.
- Dependências PHP registradas no Composer e recursos front-end empacotados via Node/Vite.

## Estrutura

- `app/`: controllers, models e regras de aplicação.
- `routes/`: endpoints web e API.
- `database/`: migrações e artefatos de persistência.
- `resources/views/`: interface.
- `tests/`: testes.

## Desenvolvimento local

Use uma versão de PHP compatível com `composer.json`, Composer, Node.js e um banco de dados local de testes. A partir da raiz:

```bash
composer install
cp .env.example .env
php artisan key:generate
npm install
```

Configure a conexão do banco no arquivo local `.env`, então aplique `php artisan migrate`, compile os recursos conforme `package.json` e inicie `php artisan serve`. Use somente dados de teste. Comandos como `migrate:fresh`, `migrate:reset` e `migrate:rollback` podem remover dados; não os execute em banco compartilhado ou de produção.

## Equipe

| Pessoa | Papel |
| --- | --- |
| David Enéas | Desenvolvimento Full Stack |
| Emanuele Maria | Desenvolvimento Front End |
| Pedro Antonio | QA |

**Estado:** projeto acadêmico histórico. Antes de implantação real, revise dependências e controles de acesso. O sistema demonstra competências de arquitetura backend, modelagem relacional e integração de interfaces.
