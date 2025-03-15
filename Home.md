# Agenda API

REST API para gestão de agenda de compromissos.

***

(incluir aqui informações básicas sobre o projeto e sua arquitetura)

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