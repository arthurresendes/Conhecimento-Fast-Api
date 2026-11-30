# Conhecimento-Fast-API

Repositório público de estudos, exercícios e projetos práticos desenvolvidos em Python com FastAPI, Pydantic e SQLAlchemy.

O projeto reúne implementações independentes que demonstram desde conceitos básicos de APIs REST até aplicações organizadas em camadas, com modelos de banco de dados, schemas de entrada e saída, dependências assíncronas, autenticação com JWT e integrações com front-end.

Repositório: [arthurresendes/Conhecimento-Fast-Api](https://github.com/arthurresendes/Conhecimento-Fast-Api)

## Índice

- [Descrição e objetivo](#descrição-e-objetivo)
- [Stack tecnológica](#stack-tecnológica)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Principais implementações](#principais-implementações)
- [Conhecimentos técnicos aplicados](#conhecimentos-técnicos-aplicados)
- [Arquitetura e funcionamento](#arquitetura-e-funcionamento)
- [Como executar o projeto](#como-executar-o-projeto)
- [Variáveis e configurações](#variáveis-e-configurações)
- [Considerações finais](#considerações-finais)

## Descrição e objetivo

Este repositório foi construído como uma base prática de aprendizado de desenvolvimento backend com FastAPI. Ele apresenta uma evolução de conhecimentos que inclui:

- Criação de endpoints HTTP.
- Manipulação de parâmetros de rota e query parameters.
- Validação de dados com Pydantic.
- Implementação de operações CRUD.
- Persistência de dados com SQLAlchemy.
- Uso de SQLite para estudos locais.
- Separação de schemas, modelos, serviços e endpoints.
- Sessões síncronas e assíncronas.
- Autenticação baseada em JWT.
- Hashing de senhas.
- Organização em versões de API.
- Injeção de dependências.
- Integração entre API FastAPI e front-end em JavaScript.
- Migração de banco de dados com Alembic.
- Documentação automática dos endpoints por meio do Swagger/OpenAPI gerado pelo FastAPI.

O conteúdo está organizado em três grandes áreas:

- `Aprendizado`: experimentos progressivos sobre FastAPI, SQLAlchemy e autenticação.
- `Projetos`: APIs estruturadas em modelos de domínio mais completos.
- `exercicios`: atividades menores para prática de conceitos isolados.

### Objetivo técnico

O objetivo do repositório é demonstrar como construir APIs REST em Python com uma evolução clara de complexidade. As implementações começam com dados armazenados em memória e terminam em aplicações com:

- Banco SQLite.
- SQLAlchemy ORM.
- Sessões assíncronas.
- Schemas Pydantic.
- Endpoints versionados.
- Relacionamentos entre entidades.
- Dependências reutilizáveis.
- Erros HTTP.
- Login e autorização.
- Separação entre regras de acesso e modelo persistido.

## Stack tecnológica

| Tecnologia | Finalidade no projeto |
|---|---|
| Python | Linguagem utilizada em toda a implementação backend |
| FastAPI | Criação das APIs, rotas, validação, documentação e injeção de dependências |
| Uvicorn | Servidor ASGI usado para execução das aplicações |
| Pydantic | Definição dos modelos de entrada e saída da API |
| Pydantic Settings | Centralização de configurações e variáveis da aplicação |
| SQLAlchemy | Mapeamento objeto-relacional e comunicação com bancos SQLite |
| SQLAlchemy Async | Execução assíncrona de operações SQL |
| aiosqlite | Driver assíncrono utilizado por SQLite |
| SQLite | Banco de dados local usado pelos projetos |
| Alembic | Estrutura de migrações para o exemplo da API de pedidos |
| Passlib | Contexto de hashing de senhas |
| PBKDF2 SHA-256 | Algoritmo utilizado em parte da implementação de segurança |
| python-jose | Criação e validação de tokens JWT |
| OAuth2 | Fluxo utilizado para obter e enviar credenciais |
| python-multipart | Suporte ao formulário utilizado no fluxo de login |
| python-dotenv | Carregamento de arquivos `.env` em exemplos específicos |
| bcrypt | Demonstração de contexto criptográfico em alguns exercícios |
| pytz | Definição de timezone para emissão e expiração de tokens |
| JavaScript | Comunicação do front-end com a API por `fetch` |
| HTML | Páginas de cadastro e listagem do gerenciador de usuários |
| CORS Middleware | Configuração da API para permitir o consumo pelo front-end |
| Swagger/OpenAPI | Documentação interativa gerada automaticamente pelo FastAPI |

## Estrutura do projeto

```text
Conhecimento-Fast-Api/
├── .gitattributes
├── .gitignore
├── README.md
├── Aprendizado/
│   ├── AP2/
│   │   └── aulas/
│   │       ├── alembic/
│   │       ├── auth_routes.py
│   │       ├── order_routes.py
│   │       ├── dependecias.py
│   │       ├── models.py
│   │       ├── main.py
│   │       ├── banco.db
│   │       └── requirements.txt
│   ├── FAMP/
│   │   ├── secao02/
│   │   ├── secao03_p1/
│   │   ├── secao03_p2/
│   │   ├── secao04/
│   │   ├── secao05/
│   │   └── secao06/
│   └── SQLAlchemy/
│       ├── Aula/
│       └── API/
│           └── Users/
├── Projetos/
│   ├── Cliente/
│   ├── Escola/
│   ├── Gerenciamento_users/
│   │   └── Front-end/
│   └── Projeto_Estoque/
└── exercicios/
    ├── Conceitos/
    ├── Endpoints/
    │   └── CRUD/
    ├── Get/
    ├── Postt/
    └── aula02/
```

### Arquivos da raiz

#### `.gitignore`

O arquivo ignora arquivos com a extensão `.env` e arquivos terminados em `.txt`. Essa configuração está relacionada à proteção de arquivos de ambiente e à exclusão de documentos ou dependências textuais.

#### `.gitattributes`

Configura a detecção automática de arquivos de texto e define a normalização de quebra de linha como LF.

#### `README.md`

Contém uma descrição resumida anterior do repositório. Este documento substitui essa apresentação por uma análise técnica baseada na implementação atual.

### Aprendizado

A pasta `Aprendizado` representa a evolução dos estudos em FastAPI e SQLAlchemy. Os conteúdos são organizados por curso, seção e nível de complexidade.

#### `Aprendizado/AP2/aulas`

Demonstra uma API com autenticação, pedidos e usuários.

##### `main.py`

Ponto de entrada da API.

Responsabilidades:

- Criar uma instância de FastAPI.
- Carregar variáveis de ambiente.
- Instanciar o contexto de criptografia.
- Registrar os routers de autenticação e pedidos.

##### `auth_routes.py`

Implementa:

- Rota raiz de autenticação.
- Rota para criação de contas.
- Busca de usuário por e-mail.
- Prevenção de usuários duplicados.
- Inserção de um usuário no banco.

##### `order_routes.py`

Define o router `/pedidos`. A implementação descreve que as rotas de pedidos devem exigir autenticação e apresenta uma resposta inicial para a área protegida.

##### `models.py`

Define os modelos SQLAlchemy usados pela aplicação:

- `Usuario`.
- `Pedido`.
- `ItensPedidos`.

Também demonstra relações por meio de foreign keys:

- Pedidos referenciam usuários.
- Itens de pedido referenciam pedidos.

##### `dependecias.py`

Implementa o gerador de sessão usado pelo FastAPI. A função cria uma sessão SQLAlchemy e encerra o recurso no bloco `finally`.

##### `alembic`

Contém uma estrutura de migração do banco:

- `env.py`: integração entre Alembic e SQLAlchemy.
- `versions/`: arquivo de migração inicial.
- `script.py.mako`: template usado pelo Alembic.
- `alembic.ini`: configuração principal das migrações.

##### `banco.db`

Banco SQLite criado para persistir os registros usados nos exercícios desta etapa.

#### `Aprendizado/FAMP`

Contém uma progressão de módulos utilizados para estudos.

##### `secao02`

Apresenta conceitos iniciais, como criação da aplicação FastAPI e primeiros endpoints.

##### `secao03_p1`

Introduz modelos Pydantic e exemplos básicos de resposta HTTP.

##### `secao03_p2`

Separa a aplicação em routers:

- `routes/usuario_router.py`: rotas relacionadas a usuários.
- `routes/curso_routes.py`: rotas relacionadas a cursos.

A divisão em routers permite registrar recursos independentes na instância principal da aplicação.

##### `secao04`

Representa uma organização de API baseada em:

- `api/v1`.
- `core`.
- `models`.
- `schemas`.
- Banco SQLite.
- Script de criação de tabelas.

Essa estrutura demonstra a separação entre configuração, acesso ao banco, representação persistida e contratos HTTP.

##### `secao05`

Amplia a arquitetura da seção anterior e apresenta um CRUD completo de cursos.

Arquivos relevantes:

- `api/v1/endpoints/curso.py`: operações HTTP.
- `core/database.py`: engine e sessão assíncrona.
- `models/curso_model.py`: modelo ORM.
- `schemas/`: modelos de entrada e saída.
- `criar_tabelas.py`: inicialização da estrutura.
- `faculdade2.db`: banco SQLite persistido.

##### `secao06`

É a implementação mais avançada da área de aprendizado.

Responsabilidades principais:

- Autenticação por e-mail e senha.
- Geração de hashes de senha.
- Geração e validação de tokens JWT.
- Recuperação do usuário autenticado.
- CRUD de usuários.
- CRUD de artigos.
- Relacionamento entre usuários e artigos.
- Organização em API versionada.

Os principais módulos são:

- `core/configs.py`: configurações, banco, JWT e tempo de expiração.
- `core/database.py`: engine assíncrona.
- `core/deps.py`: sessão e usuário autenticado.
- `core/security.py`: geração e verificação de hash.
- `core/auth.py`: autenticação e criação de tokens.
- `models/usuario_model.py`: entidade de usuário.
- `models/artigo_model.py`: entidade de artigo.
- `schemas/usuario_schema.py`: contratos Pydantic.
- `schemas/artigo_schema.py`: contrato de artigo.
- `api/v1/endpoints/usuario.py`: operações de usuário e login.
- `api/v1/endpoints/artigo.py`: operações de artigo.

#### `Aprendizado/SQLAlchemy`

##### `Aula/main.py`

Apresenta uso direto de SQLAlchemy para manipulação de dados, incluindo a criação da engine e execução de operações sobre `dados.db`.

##### `API/Users`

Implementa uma API CRUD completa para usuários.

O módulo `models.py` demonstra atributos ORM como:

- Chave primária.
- Autoincremento.
- Campos únicos.
- Strings.
- Inteiros.
- Floats.
- Booleans.

Os endpoints permitem listar, cadastrar, atualizar todos os campos, atualizar campos específicos e excluir usuários.

### Exercícios

#### `exercicios/Conceitos`

Contém um laboratório para recursos fundamentais do FastAPI.

Demonstrado neste arquivo:

- Rota raiz.
- Path parameters.
- Query parameters.
- Schemas Pydantic.
- Response models.
- Dependências.
- CRUD em memória.
- Exceções HTTP.
- Atualização parcial de e-mail.

Os dados são mantidos em uma lista da memória do processo. A aplicação não utiliza banco nessa implementação.

#### `exercicios/Endpoints`

Possui exemplos isolados de endpoints para resolver exercícios pequenos.

Pasta `CRUD`:

- `alunos.py`: CRUD completo armazenado em um dicionário.
- `modelAluno.py`: schema Pydantic usado pelos registros.

Os demais arquivos apresentam exemplos de:

- Rotas aleatórias.
- Carrinho.
- Conversão de graus.
- Palíndromo.
- Manipulação de alunos.

#### `exercicios/Get`

Apresenta exercícios de leitura por meio do método HTTP GET.

Os arquivos demonstram:

- Respostas simples.
- Parâmetros.
- Rotas estáticas e dinâmicas.

#### `exercicios/Postt`

Demonstra requisições POST e entrada de dados por Pydantic.

Os arquivos `models01.py` e `models02.py` mostram a separação entre o contrato recebido pela API e a lógica utilizada pela aplicação.

#### `exercicios/aula02`

Contém exercícios introdutórios utilizados para praticar criação de rotas e modelos.

### Projetos

A pasta `Projetos` contém implementações mais completas que reproduzem cenários de negócio.

#### `Projetos/Escola`

API REST para administrar alunos, professores e matérias.

##### `main.py`

Ponto de entrada.

Principais responsabilidades:

- Criar a aplicação FastAPI.
- Registrar o router versionado.
- Executar o servidor Uvicorn em modo de recarga.

##### `core/configs.py`

Centraliza:

- Prefixo da API.
- URL assíncrona do SQLite.
- Classe base SQLAlchemy.

A classe `Settings` utiliza Pydantic Settings. O banco padrão é `sqlite+aiosqlite:///./escola.db`.

##### `core/database.py`

Cria:

- Engine assíncrona.
- Factory de `AsyncSession`.
- Configurações de transação.

##### `core/deps.py`

Define `get_session`, uma dependência que:

- Cria uma sessão assíncrona.
- Disponibiliza a sessão ao endpoint.
- Fecha a sessão ao concluir a operação.

##### `models`

Contém os modelos ORM:

- `AlunoModel`.
- `ProfessorModel`.
- `MateriaModel`.

`MateriaModel` referencia `ProfessorModel` por uma chave estrangeira.

##### `schemas`

Os schemas Pydantic representam os dados usados nas operações HTTP.

O schema de aluno inclui:

- ID opcional.
- Nome.
- Idade.
- Ano escolar.

A configuração `from_attributes = True` permite representar objetos SQLAlchemy em respostas Pydantic.

##### `api/v1/api.py`

Agrega os routers da API:

- `/api/v1/alunos`.
- `/api/v1/professores`.
- `/api/v1/materias`.

##### `api/v1/endpoints/aluno.py`

Implementa o CRUD completo de alunos:

- `POST` para criação.
- `GET` para listagem.
- `GET` por ID.
- `PUT` para atualização.
- `DELETE` para exclusão.

Na atualização, o endpoint busca o registro pelo ID e altera os campos nome, idade e ano escolar.

Caso o aluno não exista, a API lança `HTTPException` com status `404`.

##### `criar_tabelas.py`

Remove e recria todas as tabelas da base configurada.

Esse script importa `models.__all_models` para assegurar que todas as entidades ORM sejam registradas antes da criação das tabelas.

#### `Projetos/Cliente`

API assíncrona para controle de clientes.

Estrutura:

- `api/endpoint/rotas.py`.
- `core/database.py`.
- `models/cliente.py`.
- `schemas/cliente.py`.
- `cliente.db`.

##### `main.py`

Cria a aplicação, registra o router e define uma tabela no evento de inicialização. Também estabelece o servidor Uvicorn.

##### `models/cliente.py`

Define a tabela `clientes` com:

- ID.
- Nome.
- Idade.
- Salário.

##### `schemas/cliente.py`

Separa o contrato completo usado na criação do contrato externo usado em respostas:

- `CreateClie`: dados recebidos.
- `CreateOut`: dados enviados no retorno.

##### `api/endpoint/rotas.py`

Implementa:

- Rota padrão.
- Listagem completa.
- Busca por ID.
- Cadastro.
- Atualização.
- Exclusão.

As operações usam `AsyncSession` e SQLAlchemy `select`.

Os retornos são complementados por status HTTP explícitos e erros `404` para registros inexistentes.

#### `Projetos/Projeto_Estoque`

API assíncrona para cadastro e controle de produtos.

Estrutura:

- `api/endpoints/routes.py`.
- `core/database.py`.
- `models/models.py`.
- `schemas/schemas.py`.
- `estoque.db`.

##### `models/models.py`

Define a entidade `Produto`:

- Nome.
- Preço.
- Quantidade.
- Promoção.

##### `schemas/schemas.py`

Define:

- `ProdutoCreate`: dados enviados pelo cliente.
- `ProdutoOut`: dados retornados pela API.

##### `core/database.py`

Cria uma engine assíncrona para SQLite e uma fábrica de `AsyncSession`.

##### `api/endpoints/routes.py`

Implementa:

- Cadastro de produto.
- Listagem.
- Busca por ID.
- Atualização.
- Exclusão.
- Validação `404`.

A implementação utiliza `model_dump()` para transformar o modelo Pydantic em atributos aceitos pelo modelo SQLAlchemy.

#### `Projetos/Gerenciamento_users`

Projeto completo que integra FastAPI, SQLite e um front-end HTML/JavaScript.

##### Backend

`main.py` concentra:

- Instância FastAPI.
- Engine SQLite.
- Sessão SQLAlchemy.
- Modelo `UserDB`.
- Schema Pydantic `User`.
- CORS.
- Endpoints `GET` e `POST`.

Os endpoints permitem:

- Listar usuários.
- Cadastrar usuário.

A criação da tabela ocorre por `Base.metadata.create_all(bind=engine)`.

##### `Front-end/cadastro.html`

Página destinada ao cadastro de usuários.

##### `Front-end/listagem.html`

Página destinada à exibição da lista de usuários.

##### `Front-end/adicionandoUser.js`

Preenche os dados do formulário em um objeto JSON e envia por `fetch`:

```http
POST [http://127.0.0.1:8000/users](http://127.0.0.1:8000/users)
```

##### `Front-end/listandoUser.js`

Executa uma requisição `GET` ao backend e transforma a resposta em elementos HTML do tipo lista.

##### `users.db`

Banco SQLite usado pelo projeto.

## Principais implementações

### CRUD em memória

É a base dos primeiros exercícios.

A aplicação mantém registros em:

- Dicionário.
- Lista global.

A operação é executada diretamente no processo.

Exemplo encontrado em:

- `exercicios/Endpoints/CRUD/alunos.py`.
- `exercicios/Conceitos/main.py`.

Esse modelo demonstra os métodos HTTP sem a complexidade de uma base persistente.

### CRUD persistido com SQLite e SQLAlchemy

Projetos como `Cliente` e `Projeto_Estoque` usam:

- Engine SQLAlchemy.
- `AsyncSession`.
- Sessão gerada por dependência.
- Modelos ORM.
- Schemas Pydantic.
- Queries assíncronas.
- Commit e refresh da transação.

O fluxo de criação de um recurso é:

1. O cliente envia dados JSON.
2. Pydantic valida o conteúdo.
3. O FastAPI transforma os dados no schema.
4. A dependência fornece uma sessão.
5. O modelo SQLAlchemy é criado.
6. `db.add()` registra o objeto na sessão.
7. `await db.commit()` persiste a transação.
8. `await db.refresh()` atualiza os dados gerados pelo banco.
9. O objeto é convertido pelo response model.

### API organizada por camadas

O projeto de `Escola` demonstra uma arquitetura em camadas:

- `api`: composição e endpoints.
- `core`: configurações, engine e dependências.
- `models`: entidades persistidas.
- `schemas`: contratos Pydantic.
- `main.py`: inicialização da aplicação.

Essa organização reduz acoplamento entre o HTTP, o modelo de dados e a infraestrutura SQLite.

### Injeção de dependências

O FastAPI injeta:

- Sessões de banco.
- Usuário autenticado.
- Schemas de login.
- Funções auxiliares.

Exemplo:

```python
db: AsyncSession = Depends(get_session)
```

A mesma dependência pode ser aplicada a vários endpoints sem duplicar a criação e o fechamento da sessão.

### Autenticação com JWT

Na seção `secao06`, o fluxo de autenticação utiliza:

- `OAuth2PasswordBearer`.
- Formulário `username`/`password`.
- Busca do usuário pelo e-mail.
- Verificação da senha com hash.
- Geração de token JWT.
- Validação do token em um endpoint protegido.
- Recuperação do usuário por meio do campo `sub`.

O campo `sub` contém o ID do usuário convertido em string. O token é assinado com `JWT_SECRET` e algoritmo `HS256`.

### Hash seguro de senhas

A implementação utiliza `CryptContext` com `pbkdf2_sha256`.

A senha original não é persistida diretamente:

- `gerar_hash_senha()` cria o hash.
- `verificar_senha()` valida a senha informada no login.

O login compara a senha recebida com o hash armazenado no banco.

### Integração entre usuário e artigo

Os modelos demonstram um relacionamento ORM:

- `UsuarioModel` possui uma lista de artigos.
- `ArtigoModel` possui uma foreign key para o usuário.
- `relationship()` permite navegar entre criador e artigos.
- `back_populates` mantém os dois lados do relacionamento.

A associação permite buscar um usuário junto dos artigos associados.

### Integração front-end e backend

O projeto `Gerenciamento_users` demonstra comunicação de uma página HTML com uma API FastAPI.

Fluxo de cadastro:

1. JavaScript lê os campos do formulário.
2. Os dados são convertidos em objeto.
3. `JSON.stringify()` gera o corpo JSON.
4. `fetch()` envia uma requisição `POST`.
5. O FastAPI valida o Pydantic `User`.
6. A sessão cria o registro SQLAlchemy.
7. O registro é persistido no SQLite.
8. O backend retorna o objeto criado.

Fluxo de listagem:

1. JavaScript envia uma requisição `GET`.
2. A API busca os usuários no banco.
3. A resposta JSON é recebida.
4. A interface cria os elementos HTML.

## Conhecimentos técnicos aplicados

### FastAPI

FastAPI é utilizado para:

- Definir rotas.
- Associar métodos HTTP.
- Validar dados.
- Configurar status codes.
- Produzir documentação OpenAPI.
- Tratar erros HTTP.
- Organizar grupos de endpoints.

Esse conhecimento aparece em todos os diretórios de implementação da API.

### APIs REST

Os projetos demonstram:

- `GET` para leitura.
- `POST` para criação.
- `PUT` para substituição ou atualização completa.
- `PATCH` para atualização parcial.
- `DELETE` para exclusão.

Também foram utilizados parâmetros de rota, query parameters, response models e tags de documentação.

### Pydantic

Pydantic transforma dados JSON em objetos validados.

Os schemas são usados para:

- Nomear campos permitidos.
- Definir tipos.
- Diferenciar entrada e saída.
- Retornar respostas consistentes.
- Validar e-mails.
- Tratar campos opcionais.
- Converter modelos ORM em documentos Pydantic.

### SQLAlchemy ORM

SQLAlchemy é usado para:

- Declarar tabelas.
- Definir chaves primárias.
- Definir autoincrementos.
- Definir índices.
- Definir campos únicos.
- Definir foreign keys.
- Configurar relacionamentos.
- Executar consultas assíncronas.

### Banco SQLite

SQLite é utilizado como banco local em diversos projetos.

O banco permite:

- Persistir dados sem servidor externo.
- Executar operações CRUD.
- Armazenar modelos relacionados.
- Realizar a criação da estrutura no evento de startup.
- Recriar tabelas em scripts específicos.

### Sessões assíncronas

O uso de `AsyncSession` permite que operações de banco sejam executadas sem bloquear a execução assíncrona da aplicação.

A dependência gerencia:

- Criação da sessão.
- Disponibilização ao endpoint.
- Execução da operação.
- Commit da transação.
- Fechamento do recurso.

### Dependências do FastAPI

A injeção de dependências aparece em:

- Acesso ao banco.
- Usuário autenticado.
- Sessões.
- Tokens OAuth2.
- Fornecimento de dados auxiliares.

Esse padrão evita repetição e centraliza recursos compartilhados.

### Organização em API v1

O projeto `Escola` e a seção de autenticação utilizam prefixos como `/api/v1`.

Essa organização permite:

- Centralizar recursos.
- Diferenciar versões.
- Evoluir a API sem substituir diretamente todas as rotas.

### Tratamento de erros HTTP

Os endpoints utilizam `HTTPException` para situações como:

- Registro não encontrado.
- Dados de login incorretos.
- Credenciais ausentes ou inválidas.
- Idade inválida em um exercício.
- Usuário não localizado.

Os status codes utilizados incluem:

- `200 OK`.
- `201 Created`.
- `202 Accepted`.
- `204 No Content`.
- `400 Bad Request`.
- `401 Unauthorized`.
- `404 Not Found`.

### Autenticação e segurança

O repositório demonstra:

- Hashing de senha.
- Login por OAuth2 Password.
- Token bearer.
- JWT assinado.
- Validação de assinatura.
- Expiração configurável.
- Extração do ID do usuário do token.
- Recuperação do usuário autenticado.

### CORS

O projeto de Gerenciamento de Usuários utiliza `CORSMiddleware` para permitir que o HTML e o JavaScript executados em outro contexto acessem a API.

As configurações permitem origens, métodos e cabeçalhos gerais.

### Separação entre modelo e schema

O projeto demonstra a separação entre:

- Modelo SQLAlchemy: representa a tabela.
- Schema Pydantic: representa o contrato HTTP.
- Endpoint: coordena entrada, persistência e resposta.

Essa separação evita que todos os campos internos sejam expostos diretamente pela API.

## Arquitetura e funcionamento

O repositório possui três níveis principais de arquitetura.

### 1. Exercícios monolíticos

São aplicações pequenas em que:

- As rotas são declaradas no mesmo arquivo.
- Dados podem ficar em listas ou dicionários.
- Não existe persistência externa.
- O objetivo é validar o funcionamento básico do FastAPI.

### 2. API com separação em módulos

Essas aplicações dividem:

- Configuração.
- Banco.
- Modelos.
- Schemas.
- Routers.
- Ponto de entrada.

O projeto `Escola` é o principal exemplo dessa organização.

### 3. API com segurança e relacionamento

A seção de aprendizado `FAMP/secao06` adiciona:

- JWT.
- OAuth2.
- Hash de senha.
- Usuário autenticado.
- Relacionamento entre entidades.
- Schemas específicos.

Fluxo geral de uma requisição protegida:

1. O cliente envia o token no cabeçalho `Authorization`.
2. `OAuth2PasswordBearer` extrai o valor.
3. `jwt.decode()` valida assinatura e expiração.
4. O campo `sub` é convertido em ID.
5. Uma sessão assíncrona busca o usuário.
6. Caso o usuário não exista ou o token seja inválido, ocorre erro `401`.
7. Caso o usuário exista, o objeto é disponibilizado ao endpoint.

## Como executar o projeto

Como existem várias aplicações independentes, cada projeto deve ser executado dentro de seu próprio diretório.

Pré-requisitos gerais:

- Python 3.10 ou superior.
- `pip`.
- Ambiente virtual opcional, mas recomendado.
- Dependências instaladas por meio dos arquivos `requirements.txt`.
- SQLite disponível através dos módulos Python.

### Clonar o repositório

```bash
git clone [https://github.com/arthurresendes/Conhecimento-Fast-Api.git](https://github.com/arthurresendes/Conhecimento-Fast-Api.git)
cd Conhecimento-Fast-Api
```

### Criar ambiente virtual

No Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

No Linux ou macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Executar um exercício simples

Dentro do diretório:

```bash
cd exercicios/Conceitos
pip install fastapi uvicorn pydantic
python main.py
```

Por padrão, o script inicia em:

```text
[http://127.0.0.1:8000](http://127.0.0.1:8000)
```

Documentação interativa:

```text
[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
```

### Executar o CRUD de alunos

```bash
cd exercicios/Endpoints/CRUD
pip install fastapi uvicorn pydantic
python alunos.py
```

### Executar o projeto Escola

Primeiro instale as dependências específicas:

```bash
cd Projetos/Escola
pip install -r requirements.txt
```

Crie as tabelas:

```bash
python criar_tabelas.py
```

Inicie a API:

```bash
python main.py
```

Endpoints principais:

- `http://127.0.0.1:8000/api/v1/alunos`
- `http://127.0.0.1:8000/api/v1/professores`
- `http://127.0.0.1:8000/api/v1/materias`
- `http://127.0.0.1:8000/docs`

### Executar o projeto Cliente

```bash
cd Projetos/Cliente
pip install fastapi uvicorn sqlalchemy aiosqlite pydantic
python main.py
```

O banco `cliente.db` é criado no evento de startup.

### Executar o projeto Estoque

```bash
cd Projetos/Projeto_Estoque
pip install fastapi uvicorn sqlalchemy aiosqlite pydantic
python main.py
```

O banco `estoque.db` é criado no evento de startup.

### Executar o Gerenciamento de Usuários

Instale as dependências mínimas:

```bash
pip install fastapi uvicorn sqlalchemy pydantic
```

Execute:

```bash
cd Projetos/Gerenciamento_users
python main.py
```

A API será iniciada em:

```text
[http://127.0.0.1:8000](http://127.0.0.1:8000)
```

Depois abra:

- `Front-end/cadastro.html`
- `Front-end/listagem.html`

As páginas enviam requisições para `http://127.0.0.1:8000/users`.

### Executar o exemplo FAMP seção 06

```bash
cd Aprendizado/FAMP/secao06
pip install -r requirements.txt
python criar_tabelas.py
python main.py
```

Crie um usuário com `POST /api/v1/usuarios/signup` e autentique com `POST /api/v1/usuarios/login`.

### Executar um servidor diretamente pelo Uvicorn

Para aplicações que possuem `app = FastAPI()` em `main.py`, o comando tradicional é:

```bash
uvicorn main:app --reload
```

As portas podem ser ajustadas pelo Uvicorn:

```bash
uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

## Variáveis e configurações

### Arquivo `.env`

Alguns exemplos carregam `.env` por meio de `python-dotenv`.

A implementação encontrada em `Aprendizado/AP2/aulas/main.py` procura:

```env
SECRET_KEY
```

Exemplo ilustrativo:

```env
SECRET_KEY=seu_valor
```

A implementação não fornece um exemplo válido ou específico da chave, mas demonstra como carregar a variável com `load_dotenv()` e `os.getenv()`.

### Configuração JWT da seção 06

A configuração de segurança é definida em `Aprendizado/FAMP/secao06/core/configs.py`.

Ela contém:

- Prefixo da API.
- URL do banco SQLite.
- Algoritmo JWT.
- Tempo de expiração.
- Secret JWT.

O token expira após sete dias, conforme:

```python
ACCESS_TOKEN_EXPIRE_MINUTES: int = 60 * 24 * 7
```

Para uso real, o segredo JWT deve ser retirado do código-fonte e armazenado em uma variável de ambiente.

### Banco de dados

O banco pode ser criado de duas formas:

- Executando um script como `criar_tabelas.py`.
- Executando a criação no evento startup.
- Executando `Base.metadata.create_all`.

A URL SQLite usada no projeto `Escola` é:

```text
sqlite+aiosqlite:///./escola.db
```

Cada projeto depende do diretório a partir do qual o processo é executado. É recomendado iniciar a aplicação dentro da pasta específica do projeto.

### Migrações Alembic

A pasta `Aprendizado/AP2/aulas/alembic` contém a estrutura inicial de migração.

Comandos normalmente associados ao Alembic são:

```bash
alembic revision --autogenerate -m "initial migration"
alembic upgrade head
```

Esses comandos são compatíveis com a estrutura existente, mas não substituem a configuração específica do ambiente.

### Convenções observadas

Os principais padrões identificados no repositório são:

- Funções assíncronas com `async def` em APIs assíncronas.
- Uso de `Depends` para serviços compartilhados.
- Separação entre `models`, `schemas` e `routes`.
- Prefixos `/api/v1` em algumas versões da API.
- Uso de status HTTP explícitos.
- Uso de `HTTPException` para erros encontrados.
- Response models Pydantic.
- `AsyncSession` em projetos com SQLite assíncrono.
- `Session` síncrona em projetos didáticos.
- Ponto de entrada em `main.py`.
- Estrutura de diretórios por responsabilidade.

## Considerações finais

O repositório demonstra uma progressão consistente no aprendizado de APIs com FastAPI:

- Inicia com retornos simples e dados em memória.
- Evolui para Pydantic e validação.
- Introduz SQLAlchemy e bancos SQLite.
- Separa API, banco, modelos e schemas.
- Implementa operações assíncronas.
- Organiza endpoints em routers versionados.
- Integra autenticação e JWT.
- Demonstra comunicação com JavaScript.

Os projetos mais completos para avaliação técnica são:

- `Projetos/Escola`.
- `Projetos/Cliente`.
- `Projetos/Projeto_Estoque`.
- `Projetos/Gerenciamento_users`.
- `Aprendizado/FAMP/secao06`.
- `Aprendizado/SQLAlchemy/API/Users`.

A combinação dessas implementações demonstra competências em desenvolvimento backend, modelagem de dados, persistência, autenticação, organização em camadas e integração entre API e front-end.
