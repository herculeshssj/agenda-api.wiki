# Agenda API

REST API para gestão de agenda de compromissos.

***

O objetivo da API é realizar a gestão de agenda de compromissos, onde o usuário pode registrar detalhes do compromisso, local, dia e horário de início e fim. Os compromissos registrados podem ser confirmados, indicando que o evento acontecerá; atendido, indicando que o compromisso aconteceu, ou cancelado, para os compromissos que não aconteceram por indisponibilidade.

Para a construção da API, foi usado a linguagem Python 3.11, com o uso da biblioteca FastAPI. A escolha da biblioteca foi em virtude da rapidez no desenvolvimentos de endpoints REST de forma mais simples que o framework Flask e Django, e facilidade de manutenção do código. 

Foi utilizado base SQlite por conta da simplicidade da API. Outros SGBDs podem ser utilizados, tanto SQL quanto NoSQL, dependendo da quantidade de dados que a API irá gerenciar.

Os endpoints ficam no arquivo principal do projeto (_main.py_), onde as requisições são tratadas e os dados são enviados para a camada de persistência, implementado no arquivo _db.py_. A camada de persistência é responsável pela conexão com a base SQlite e execução das consultas.

A definição das entidade de domínio estão no arquivo _model.py_. Lá tem a classe **Agenda** que representa a entidade criada na base de dados, o objeto de valor **AgendaVO** para auxiliar no recebimento de novos dados, e a enumeração **EstadoAgenda**, com a definição dos estados que um compromisso pode ter.

**Modelo de dados**
```python
class Agenda:
    id: int
    titulo: str
    descricao: str
    dataInicio: datetime
    dataFim: datetime
    local: str
    estadoAtualAgenda: str
```

**Métodos REST implementados:**
- GET: / - lista todas as agendas cadastradas;
- POST: / - cadastra uma nova agenda;
- PUT: /{id} - atualiza uma agenda existente;
- DELETE: /{id} - exclui uma agenda existente;
- PATCH: /{id}/{status} - altera o estado de uma agenda existente.

Estados possíveis para uma agenda: RECEBIDO, CONFIRMADO, ATENDIDO, CANCELADO.

**Backlog elaborado para construção da API**:
- Preparação do ambiente de desenvolvimento (Git, VSCode, Dev container);
- Instalação das dependências;
- Criação da estrutura do projeto Python;
- Criação da base SQlite;
- Codificação do método de consulta (GET);
- Codificação do método de cadastro (POST);
- Codificação do método de atualização (PUT);
- Codificação do método de exclusão (DELETE);
- Codificação de método para alterar estado (PATCH);
- Elaboração de testes unitários;
- Criação do Dockerfile;
- Finalização da documentação.

***
## Configuração do ambiente de desenvolvimento

**Requisitos:**
- Python 3.11 ou superior;
- IDE com suporte a Python (Pycharm, VSCode, etc).

O projeto não está preso a nenhuma IDE em específico, podendo ser editado usando editores de texto mais simples como Vim e Emacs. O projeto é compatível com ambiente Windows, Linux e Mac.

**Configuração do virtualenv**

Faça o clone do repositório:

```sh
git clone https://github.com/herculeshssj/agenda-api.git
```

Dentro da pasta **agenda-api**, crie um novo ambiente virtual Python:

```sh
python -m venv venv
```

Ative o ambiente virtual:

_Ambiente Linux_

```sh
source venv/bin/activate
```

_Windows_

```powershell
.\venv\Scripts\Activate.ps1
```

*Obs1:* No Windows é necessário permitir a execução de scripts PowerShell. Habilite rodando em um terminal PowerShell como administrador:

```sh
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

*Obs2:* Até o momento da confecção deste tutorial, o projeto não foi testado em ambiente MacOS. À princípio os passos usados para ambiente Linux funcionam em ambiente MacOS.

**Instalação de Dependências**

Faça a instalação das dependências:

```sh
pip install -r requirements.txt
```

**Estrutura da base de dados**

O projeto acompanha uma base SQlite com a tabela já criada. Segue abaixo o esquema da tabela:

```sql
create table agenda(
    id integer primary key,
    titulo text not null,
    descricao text null,
    data_inicio text not null,
    data_fim text null,
    local text null,
    estado_atual_agenda text not null
);
```

O SQlite não possui um tipo _datetime_, como os demais SGBD relacionais. Por isso foi usado o tipo _TEXT_ para representar o tipo _datetime_. Os valores dos campos _'data_inicio'_ e _'data_fim'_ são salvos no formato 'YYYY-MM-DD HH:MM:SS'.

**Execução da aplicação**

Para executar a API:

```sh
uvicorn main:app --reload
```

A API estará acessível no endereço http://127.0.0.1/8000. A lista completa de endpoints está disponível em http://127.0.0.1/8000/docs.

**Testes**

Para rodar os testes unitários, é necessário a API estar em execução.

Para executar os testes:

```sh
pytest test_main.py
```

## Deploy em produção

**Requisitos**
- Docker

**Construção da imagem**

Para construir a imagem Docker:

```sh
docker build -t agenda-api:latest .
```

Copie o arquivo **agenda.sqlite** para o diretório do seu usuário. No Windows e MacOS é C:\Users\<nome_usuario> e no Linux é /home/<nome_usuario>.

Para executar o container Docker:

```sh
docker run --name agenda-api -p 8000:8000 -v ~/agenda.sqlite:/usr/src/app/agenda.sqlite -d agenda-api:latest
```