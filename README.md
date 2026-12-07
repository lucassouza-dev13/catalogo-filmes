<div align="center">

# LusTV Ratings

Plataforma full-stack de catálogo, avaliações e comunidade de entretenimento.

[![Deploy](https://img.shields.io/badge/Deploy-Vercel-000000?style=for-the-badge&logo=vercel)](https://catalogo-filmes-sand.vercel.app/)
![Status](https://img.shields.io/badge/Status-Online-22C55E?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Full%20Stack-2563EB?style=for-the-badge)

[![Stack](https://skillicons.dev/icons?i=html,css,js,nodejs,express,postgres,supabase)](https://skillicons.dev)

[**Acessar aplicação**](https://catalogo-filmes-sand.vercel.app/) · [**Repositório Backend**](https://github.com/lucassouza-dev13/BackEnd-Cat-logo)

</div>

---

## Sobre o projeto

O LusTV Ratings é uma plataforma de entretenimento que permite descobrir, catalogar e avaliar filmes, séries, documentários e animações.

Além da exploração de títulos, a aplicação oferece recursos de comunidade, avaliações personalizadas, acompanhamento de tendências e interação entre usuários.

O projeto possui uma arquitetura full-stack, com frontend desenvolvido em JavaScript, backend em Node.js e persistência de dados em PostgreSQL.

## Demonstração

- [Aplicação publicada](https://catalogo-filmes-sand.vercel.app/)
- [Repositório Frontend](https://github.com/lucassouza-dev13/catalogo-filmes)
- [Repositório Backend](https://github.com/lucassouza-dev13/BackEnd-Cat-logo)

## Destaques técnicos

- Desenvolvimento full-stack com JavaScript.
- Integração com APIs REST externas.
- Desenvolvimento de API própria com Node.js e Express.
- Persistência de dados com PostgreSQL.
- Autenticação baseada em JWT.
- Recuperação de senha por e-mail.
- Sistema de interação entre usuários.
- Dashboard com rankings e tendências.
- Interface responsiva.
- Deploy independente de frontend e backend.

---

## Tecnologias

### Frontend

- HTML5
- CSS3
- JavaScript
- Lucide Icons
- TMDB API

### Backend

- Node.js
- Express
- PostgreSQL
- Supabase
- JWT
- Resend

### Infraestrutura

- Vercel — hospedagem do frontend.
- Render — hospedagem do backend.
- Supabase — banco de dados PostgreSQL.
- Git e GitHub — controle de versão.

## Funcionalidades implementadas

### Catálogo de entretenimento

- Catálogo de filmes, séries, documentários e animações.
- Busca global de filmes e séries.
- Exploração de títulos por categorias.
- Consulta de informações por meio da TMDB API.
- Modal com trailer, sinopse, nota e avaliações da comunidade.
- Sistema de favoritos com armazenamento local.

### Avaliações

- Avaliação de títulos de 1 a 5 estrelas.
- Publicação de comentários.
- Visualização das avaliações da comunidade.
- Associação de avaliações aos usuários.

### Comunidade

- Sistema de seguidores.
- Feed de avaliações dos usuários seguidos.
- Interação entre perfis.
- Notificações de novos seguidores.

### Dashboard

- Rankings semanais.
- Tendências globais.
- Exploração de títulos por gênero.
- Descoberta de conteúdos populares.

### Autenticação e perfil

- Cadastro de usuários.
- Login.
- Autenticação com JWT.
- Recuperação de senha por e-mail.
- Perfil individual de usuário.

## Arquitetura

A aplicação utiliza uma arquitetura separada entre frontend, backend e banco de dados.

```text
Frontend — Vercel
HTML, CSS e JavaScript
        |
        | HTTP / REST API
        |
Backend — Render
Node.js + Express
        |
        | SQL
        |
PostgreSQL — Supabase
```

O frontend também realiza integrações com a TMDB API para consultar informações sobre títulos de entretenimento.

O backend é responsável pelos recursos relacionados à autenticação, usuários, avaliações e comunidade.

## APIs e serviços externos

| Serviço | Finalidade |
|---|---|
| TMDB API | Catálogo e informações de entretenimento |
| Supabase | Persistência de dados em PostgreSQL |
| Resend | Envio de e-mails |
| API própria | Autenticação e funcionalidades da comunidade |

## Repositórios

| Projeto | Repositório |
|---|---|
| Frontend | [catalogo-filmes](https://github.com/lucassouza-dev13/catalogo-filmes) |
| Backend | [BackEnd-Cat-logo](https://github.com/lucassouza-dev13/BackEnd-Cat-logo) |

## Como executar localmente

### Frontend

Clone o repositório:

```bash
git clone https://github.com/lucassouza-dev13/catalogo-filmes.git
```

Entre na pasta:

```bash
cd catalogo-filmes
```

Utilize um servidor HTTP local, como a extensão Live Server do Visual Studio Code, para executar a aplicação.

### Backend

Clone o repositório:

```bash
git clone https://github.com/lucassouza-dev13/BackEnd-Cat-logo.git
```

Entre na pasta:

```bash
cd BackEnd-Cat-logo
```

Instale as dependências:

```bash
npm install
```

Configure as variáveis de ambiente necessárias para a conexão com o banco de dados, autenticação e serviços externos.

Consulte o repositório do backend para verificar as configurações e os comandos de inicialização.

## Deploy

A aplicação possui frontend e backend hospedados separadamente.

| Serviço | Plataforma |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Banco de dados | Supabase |

## Desenvolvedor

**Lucas Alves de Souza**

Analista de Sistemas | Desenvolvedor Full-Stack

- [GitHub](https://github.com/lucassouza-dev13)
- [LinkedIn](https://www.linkedin.com/in/lucas-alves-6873712a8)
- [Portfólio](https://meu-portfolio-six-indol.vercel.app/)

---

<div align="center">

**LusTV Ratings — Descubra, avalie e compartilhe suas histórias favoritas.**

</div>
