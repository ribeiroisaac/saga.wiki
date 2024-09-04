# Introdução
A composição do repositório Saga inclui dois repositórios de aplicações diferentes: Gerdisc e Pondoc. Neste manual serão encontrados os manuais de desenvolvedor de ambas as aplicações.
## Instalação e Deploy
Inicialmente o primeiro passo para instalação das aplicações, e a verificação de requisitos dos repositórios. Os requisitos gerais, são compostos por:
1. Docker: Versão > 20.10.0
2. Git: Versão > 2.28.0
3. Python: Versão > 3.10.0
4. Docker Compose: Versão > 1.27.0
5. MongoDB: Versão > 7.0

Estando de acordo com os requisitos, o passo seguinte é o clone do repositório Saga, que contempla os dois projetos. Para o clone:

1. Abra um terminal ou prompt de comando e execute o código abaixo:
2. git clone https://github.com/ribeiroisaac/saga.git
3. Verifique a criação dos arquivos "docker-compose.yaml" nas pastas "gerdisc" e "pondoc".

Uma vez clonado o repositório, ambas as aplicações estarão dispostas para deploy. Os passos seguintes mostrarão as etapas para deploy de ambas.

## 2.1 Gerdisc
Para deploy do Gerdisc, utilizaremos o Docker Compose. A ferramenta fará a subida da interface de Frontend, e também realiza a subida com Migration dos bancos da aplicação. Para execução:
1. No terminal ou prompt de comando, mude o diretório de trabalho para o
diretório onde está a pasta \saga\gerdisc.
2. Verifique a existência do arquivo docker-compose.yaml
3. Execute o comando docker-compose up -d

![image](https://github.com/user-attachments/assets/cda6662b-6a68-4e2a-b2e8-56374edf5272)

Após a execução do Docker Compose, será possível verificar as telas da aplicação consultando a URL “http://localhost:3000/saga/”. Com o deploy também é possível consultar o Swagger com o Catálogo de APIs e informações dos Bancos de Dados migrados.

![image](https://github.com/user-attachments/assets/5523aa1f-2b86-4124-8f66-f60cdd5b93b5)

## 2.1.1 Swagger API do Gerdisc
Para acessar o Swagger API do Gerdisc, após o deploy do Docker Compose, siga até o endereço “http://localhost:5000/index.html”.

![image](https://github.com/user-attachments/assets/be83ee33-aa29-4b50-924f-5ebb268571c2)

## 2.1.2 Banco de Dados do Gerdisc
Para acessar a estrutura do Banco de dados após a migração realizada no Docker Compose, É necessário seguir os seguintes passos:
1. Abra um aplicativo cliente de banco compatível com bancos do tipo PostgreSQL.
2. Consulte o IP Local de sua máquina. Este é o IP que será utilizado como Hostname da conexão.
3. Os parâmetros da conexão a serem preenchidos são:
- `Hostname = IP Local de conexão`
- `Database = saga`
- `Username = <Variável "PostgresUser do arquivo ‘.env’">`
- `Password = <Variável "PostgresPassword do arquivo ‘.env’">`

Após a conexão, será possível verificar o sucesso da Migration executada no Docker Compose de inicialização, com a criação das tabelas envolvidas no
esquema abaixo.

![image](https://github.com/user-attachments/assets/6fca5be1-5e40-4df3-922d-b69280741167)

## 2.2 Pondoc
Para deploy do Pondoc, utilizaremos o Docker Compose. A ferramenta fará a subida da interface de Frontend, e também realiza a subida com Migration dos bancos da aplicação. Para execução:
1. No terminal ou prompt de comando, mude o diretório de trabalho para o diretório onde está a pasta \saga\pondoc.
2. Verifique a existência do arquivo docker-compose.yaml
3. Execute o comando docker-compose up -d

![image](https://github.com/user-attachments/assets/816858cb-9b89-4968-be65-d8923757cd8c)

Após a execução do Docker Compose, será possível verificar as telas da aplicação consultando a URL “http://localhost:3000/saga/”. Com o deploy também é possível consultar informações dos Bancos de Dados migrados.

![image](https://github.com/user-attachments/assets/056088b6-df4a-4faa-9420-b21d6be31f88)

## 2.2.1 Banco de Dados do Pondoc
Para acessar a estrutura do Banco de dados após a migração realizada no Docker Compose, É necessário seguir os seguintes passos:
1. Abra um aplicativo cliente de banco compatível com bancos do tipo
PostgreSQL.
2. Consulte o IP Local de sua máquina. Este é o IP que será utilizado como
Hostname da conexão.
3. Os parâmetros da conexão a serem preenchidos são:
` Hostname = IP Local de conexão`
` Database = saga`
` Username = <Variável "PostgresUser do arquivo ‘.env’">`
` Password = <Variável "PostgresPassword do arquivo ‘.env’">`

![image](https://github.com/user-attachments/assets/827e1d5d-e2e1-497b-bebc-c88ae9ceb058)

Após a conexão, será possível verificar o sucesso da Migration executada no Docker Compose de inicialização, com a criação das tabelas envolvidas no
esquema abaixo. Nas imagens abaixo, uma breve descrição do processo efetuado na Migration do DB do Pondoc.

![image](https://github.com/user-attachments/assets/2a400222-1648-437d-9452-45df6b9a6733)

![image](https://github.com/user-attachments/assets/1d1aa8be-b054-465f-b330-34781f96fe81)

