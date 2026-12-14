# Conexão Pais — App

> **Ajudando a unir famílias e gerações.**

Aplicativo mobile do portal [Conexão Pais](https://conexaopais.com.br): artigos, colunas, revista digital, diretório
de profissionais parceiros e comunidade para quem cuida de crianças e adolescentes.

O app usa **o mesmo banco de dados e as mesmas contas do site** ([repositório do site](https://github.com/anasprenger/conexaopais)):
quem tem conta no site entra no app com o mesmo e-mail e senha, e o que é publicado em um aparece no outro.

Projeto avaliativo da disciplina de Aplicações Mobile do curso Técnico em Informática para a Internet (Senac Santa
Cruz), desenvolvido em 4 entregas.

| Boas-vindas | Início | Artigo | Minha conta |
| --- | --- | --- | --- |
| ![Boas-vindas](docs/telas/boas-vindas.png) | ![Início](docs/telas/inicio.png) | ![Artigo](docs/telas/artigo.png) | ![Minha conta](docs/telas/minha-conta.png) |

**[Baixar o APK (Android)](https://expo.dev/accounts/anasprenger/projects/conexao-pais/builds/33bcad44-4696-4db9-8cfb-97e9a5ead982)** ·
**[Documentação completa das entregas](docs/DOCUMENTACAO.md)** ·
**[Dicionário de dados](docs/banco-de-dados.md)** ·
**[Slides da apresentação](docs/apresentacao.pdf)**

## O que o app faz

- Leitura de artigos, colunas e revista digital (leitor de PDF página a página), aberta a visitantes.
- Cadastro de família ou profissional; profissionais começam **em verificação** e só publicam depois de aprovados
  pela administração.
- Curtir, salvar e comentar artigos; pergunta à equipe e formulário de contato.
- Diretório de profissionais com busca, filtro por especialidade e contato por WhatsApp.
- CRUD completo de artigos (entidade principal), com permissões por nível de usuário.
- Painel de administração: aprovar profissionais, gerenciar contas (papéis, suspensão, exclusão) e moderar conteúdo.

## Arquitetura

```mermaid
flowchart LR
    APP["App React Native (Expo)"] -->|"fetch() + Bearer Token (JWT)"| API["API REST<br/>Node.js + Express"]
    SITE["Site Conexão Pais"] --> SB
    API -->|"middlewares: JWT e nível"| API
    API -->|"SQL parametrizado (pg)"| DB
    API -->|"login e cadastro"| AUTH["Supabase Auth"]
    subgraph SB["Supabase (projeto do site)"]
        AUTH
        DB[("PostgreSQL")]
    end
```

- O app conversa só com a **API REST**. A API confere a senha no Supabase Auth, gera o **próprio JWT** e, em cada
  rota protegida, **middlewares** conferem o token e o nível do usuário (`usuario`, `profissional`, `admin`).
- A API segue camadas separadas: `routes` → `middlewares` → `controllers` (validação e regras) → `models` (SQL).
- O banco é o PostgreSQL do site; a estrutura vem das migrations do site, copiadas em `database/supabase/migrations/`.

## Tecnologias

| Camada | Tecnologia |
| --- | --- |
| App | React Native + Expo (JavaScript), React Navigation, `expo-secure-store` |
| API | Node.js 20+, Express 5, `jsonwebtoken`, `pg` |
| Banco e contas | PostgreSQL e Supabase Auth (Supabase) |
| Testes | `node:test` e PGlite (PostgreSQL em memória) |
| Build | EAS Build (APK Android) |

## Testes

A API tem **48 testes automatizados** (cadastro, login, validação do JWT, permissões por nível, CRUD e
administração). Cada arquivo de teste sobe um PostgreSQL em memória com as mesmas migrations do site, então os testes
não tocam no banco real e não precisam de configuração.

```bash
cd api
npm install
npm test
```

## Como executar

Pré-requisitos: Node.js 20+, acesso ao projeto do Supabase do site e o app Expo Go no celular (mesma rede Wi-Fi do
computador).

```bash
# API (porta 3333)
cd api
npm install
cp .env.example .env     # preencha com os dados do Supabase (passo a passo na documentação)
npm run jwt:segredo      # gera o segredo dos tokens JWT
npm run db:conferir      # confere a conexão com o banco e o Supabase Auth
npm run dev

# App (em outro terminal)
cd mobile
npm install
npx expo start
```

O passo a passo completo, com a origem de cada variável do `.env` e as soluções para problemas de conexão, está na
[seção 8 da documentação](docs/DOCUMENTACAO.md#8-como-executar).

## Estrutura

```
conexaopais.app/
├── api/        API REST (Node.js + Express): rotas, middlewares, controllers, models e testes
├── mobile/     App React Native (Expo): telas, navegação, contextos e serviços de acesso à API
├── database/   Migrations do banco do site e banco simulado para os testes
└── docs/       Documentação das entregas, dicionário de dados, telas e slides
```

## Autoria

Desenvolvido por **Ana Elisa Sprenger** ([@anasprenger](https://github.com/anasprenger) ·
[LinkedIn](https://www.linkedin.com/in/anaelisasprenger)).
