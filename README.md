# 🐳 Docker - 3º Ano Noite

Projeto desenvolvido durante a **Feira de Docker** da ETEC Zona Leste, realizada com as turmas do 3º ano do período noturno nos dias **21 e 25 de maio de 2026**.

O objetivo do projeto foi aplicar, na prática, os conceitos de containerização estudados em sala de aula, construindo um ambiente completo de desenvolvimento web com **PHP**, **MySQL** e **phpMyAdmin**, totalmente orquestrado por meio do Docker Compose.

## 📋 Sobre o projeto

Este repositório contém a estrutura de um ambiente Dockerizado com três serviços principais:

- **Web (PHP)** – aplicação PHP servida via Apache, com o código-fonte montado a partir da pasta `app`
- **Banco de dados (MySQL 5.7)** – armazenamento das informações da aplicação
- **phpMyAdmin** – interface visual para gerenciamento do banco de dados

## 🛠️ Tecnologias utilizadas

- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- PHP
- MySQL 5.7
- phpMyAdmin

## 📁 Estrutura do projeto

```
Docker-3-ano-Noite/
├── app/                 # Código-fonte da aplicação PHP
├── docker-compose.yml   # Orquestração dos containers (web, db, phpmyadmin)
├── dockerfile           # Definição da imagem do serviço web
└── README.md
```

## 🚀 Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/RafaelNunesCard/Docker-3-ano-Noite.git
   cd Docker-3-ano-Noite
   ```

2. Suba os containers com o Docker Compose:
   ```bash
   docker-compose up -d
   ```

3. Acesse a aplicação:
   - **Aplicação PHP:** [http://localhost:8080](http://localhost:8080)
   - **phpMyAdmin:** [http://localhost:8081](http://localhost:8081)
     - Servidor: `db`
     - Usuário: `root`
     - Senha: `1234`

4. Para parar os containers:
   ```bash
   docker-compose down
   ```

## 🎓 Contexto

Este projeto foi desenvolvido como parte das atividades práticas da **Feira de Docker**, evento realizado pela ETEC Zona Leste para que os alunos do 3º ano do curso técnico colocassem em prática os conhecimentos sobre containerização, orquestração de serviços e ambientes de desenvolvimento isolados.

## 👤 Autor

**Rafael Nunes Cardoso**
[GitHub](https://github.com/RafaelNunesCard)
