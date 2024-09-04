## Conexão com Banco de Dados
Os passos a seguir indicam como é feita a conexão com o banco após a inicialização do Docker. É necessário seguir os seguintes passos:
1. Abra um aplicativo cliente de banco compatível com bancos do tipo PostgreSQL.
2. Consulte o IP Local de sua máquina. Este é o IP que será utilizado como Hostname da conexão.
3. Os parâmetros da conexão a serem preenchidos são:
- `Hostname = IP Local de conexão`
- `Database = saga`
- `Username = <Variável "PostgresUser">`
- `Password = <Variável "PostgresPassword">`

Após a conexão, será possível verificar o sucesso da Migration executada no Docker Compose de inicialização, com a criação das tabelas envolvidas no esquema abaixo.

![image](https://github.com/user-attachments/assets/560f1d17-f052-495e-89cc-0316ceae0fe1)
