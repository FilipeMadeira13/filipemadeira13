<h1 align="center">Filipe Madeira</h1>

<p align="center">
  <strong>Desenvolvedor Back-end Python · Em busca da primeira oportunidade júnior</strong>
</p>

<p align="center">
  Python · Django REST Framework · FastAPI · SQL · PostgreSQL · Docker
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/carlos-filipe-madeira-de-souza-16211922a">LinkedIn</a>
  ·
  <a href="mailto:cfilipemadeira@gmail.com">E-mail</a>
</p>

## Sobre mim

Sou formado em **Análise e Desenvolvimento de Sistemas pela UNIFOR** e moro em **Fortaleza, CE**. Busco minha primeira oportunidade como **Desenvolvedor Back-end Python Júnior**, com foco em APIs REST e bancos de dados.

Meu portfólio reúne projetos pessoais nos quais pratico modelagem de dados, validação, autenticação, regras de negócio e testes automatizados, com Django e FastAPI. Também tenho projetos de análise de dados com Python, que complementam meu interesse em transformar dados em aplicações úteis.

## Projetos em destaque

### [Biblioteca de Música — API em Django REST Framework](https://github.com/FilipeMadeira13/music-library-drf)

API para catalogar álbuns, dar notas e organizá-los por artista. Construída tarefa a tarefa a partir de requisitos, backlog com critérios de aceite e registros de decisões de arquitetura (ADRs).

- CRUD de artistas e álbuns com autenticação por token.
- Regras de negócio no serializer: unicidade sem diferenciar maiúsculas, ano de lançamento válido e nota de 0 a 10.
- Data da avaliação preenchida automaticamente quando a nota muda.
- Artista com álbuns protegido contra exclusão (resposta 409).
- Filtros com django-filter, ordenação e paginação.
- Django Admin com as mesmas validações da API (nota, ano e nome único).
- Mais de 100 testes automatizados.

**Tecnologias:** Python, Django, Django REST Framework, django-filter e SQLite.

### [API Bancária Assíncrona](https://github.com/FilipeMadeira13/api-bancaria-fastapi)

API que simula cadastro de usuários, contas, depósitos, saques e consulta de extrato.

- Autenticação com JWT e operações vinculadas ao usuário autenticado.
- Validação de valores positivos e de saldo suficiente para saques.
- Persistência assíncrona com SQLModel e migrações com Alembic.
- Testes automatizados para os fluxos da API, incluindo saldo insuficiente.
- Execução com Docker Compose.

**Tecnologias:** Python, FastAPI, SQLModel, Alembic, pytest e Docker.

### [Sistema de Cardápio Digital](https://github.com/FilipeMadeira13/sistema-cardapio)

Aplicação web de pedidos para restaurantes, com catálogo, carrinho e checkout.

- Catálogo por categoria, carrinho em sessão e fluxo de checkout.
- Cadastro de clientes, login tradicional e login social com Google.
- Pedidos com controle de status e transições validadas no modelo.
- Constraints no banco e transações atômicas na criação de pedidos.

**Tecnologias:** Python, Django, django-allauth, SQLite, HTML e CSS.

### [Escola API](https://github.com/FilipeMadeira13/escola-api)

API de gestão escolar para estudantes, cursos e matrículas.

- CRUD completo e consultas de matrículas por estudante e por curso.
- Busca, ordenação, paginação, versionamento e limite de requisições.
- Permissões por modelo e validação de CPF.
- Documentação interativa com Swagger e ReDoc.

**Tecnologias:** Python, Django, Django REST Framework e SQLite.

### [Music Library — API em FastAPI](https://github.com/FilipeMadeira13/biblioteca-de-musica)

API para gerenciar artistas, álbuns e gêneros musicais.

- Relacionamentos um-para-muitos e muitos-para-muitos.
- Login com JWT e endpoints de usuários protegidos.
- Organização em modelos, schemas, rotas e dependências.

**Tecnologias:** Python, FastAPI, SQLAlchemy 2.0, Pydantic e PostgreSQL.

### Dados

- [Music Dashboard](https://github.com/FilipeMadeira13/music-dashboard): painel em Streamlit que consome a API do Last.fm, [publicado online](https://music-dashboard-filipemadeira.streamlit.app/).
- [Análise de churn](https://github.com/FilipeMadeira13/churn-analysis-project): análise de cancelamento de clientes com SQL, Python e SQLite.

## Conhecimentos aplicados

| Área | Prática nos projetos |
| --- | --- |
| APIs REST | Django REST Framework, FastAPI, CRUD, filtros, paginação e tratamento de erros |
| Validação | Serializers do DRF, Pydantic e regras de negócio nos modelos |
| Persistência | SQL, SQLite, PostgreSQL, ORM do Django, SQLAlchemy e SQLModel |
| Autenticação | Token do DRF, JWT, sessões e login social |
| Testes | Testes do Django, APITestCase, pytest e estudo de TDD |
| Desenvolvimento | Git, GitHub, pull requests, Docker e documentação de decisões |

## Aprendizado atual

Estou estudando **Docker** e **PostgreSQL** para levar a [Biblioteca de Música](https://github.com/FilipeMadeira13/music-library-drf) a um nível de produção. Próximas etapas:

- [ ] API navegável e documentação OpenAPI com Swagger
- [ ] Docker e Docker Compose
- [ ] PostgreSQL no lugar do SQLite
- [ ] Autenticação com JWT
- [ ] Cobertura de testes acima de 80%
- [ ] Integração contínua com GitHub Actions e ruff
- [ ] Deploy em nuvem

## Contato

Estou disponível para conversar sobre oportunidades de **Back-end Python Júnior**.

- **LinkedIn:** [Carlos Filipe Madeira de Souza](https://www.linkedin.com/in/carlos-filipe-madeira-de-souza-16211922a)
- **E-mail:** [cfilipemadeira@gmail.com](mailto:cfilipemadeira@gmail.com)
