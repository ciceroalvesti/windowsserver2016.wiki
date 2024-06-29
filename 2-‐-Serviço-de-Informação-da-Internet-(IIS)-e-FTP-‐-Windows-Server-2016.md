## Instalação do Serviço de Informação da Internet (IIS) e FTP

No Server Manager, vamos em "Manage" -> "Add Roles and Features", para instalar o serviço.

![Tela 2 2 - IIS e FTP - tela 1](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/ffb93b5d-2c60-4045-8cd5-d4c420bf927d)

Na primeira tela, como já foi feito o que se pede, vamos marcar a caixinha de "Skip" e em seguida clicar em "Next".

![Tela 2 2 - IIS e FTP - tela 2](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/c5b323ac-5b68-428f-bffc-33988caba189)

Já na segunda tela não iremos alterar nada, apenas clicar em "Next".

![Tela 2 2 - IIS e FTP - tela 3](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/08fff00c-6e4b-4f4e-b5de-1308749f5397)

Na terceira tela vamos deixar o servidor que já está selecionado e clicar em "Next".

![Tela 2 2 - IIS e FTP - tela 4](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/4960d0e7-d3d9-4e66-b542-0bdef763482c)

Na quarta tela vamos marcar "Web Server (IIS)", em seguida vamos clicar em "Add Feratures" e clicar em "Next".

![Tela 2 2 - IIS e FTP - tela 5](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/6918674c-a3b3-4dbc-a5f7-1ee4f638d1b9)

![Tela 2 2 - IIS e FTP - tela 6](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/a0e5e00d-03c9-4ac2-8c7d-8674b70952e5)

Na quinta e sexta tela vamos clicar em "Next".

![Tela 2 2 - IIS e FTP - tela 7](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/9ef87e3e-6591-4acd-8c49-9908df4d37e5)

![Tela 2 2 - IIS e FTP - tela 8](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/0e9e4ca7-d48e-40c5-8bbc-7c8e2099530b)

Na sétima tela:

![Tela 2 2 - IIS e FTP - tela 9](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/9337d9d4-82e8-4d1c-98a6-2c6d22684334)

![Tela 2 2 - IIS e FTP - tela 10](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/41412916-942c-4c30-8f46-39521b1d63cc)

vamos selecionar essas opções:

![image](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/1a94efd9-129d-415b-acbb-e5dcf3d3241c)
![image](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/ae5f9ffc-d858-41c1-8a00-b3fdcfa117d8)
![image](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/3b80e096-f983-4ace-97b0-3ef3e1e40105)
![image](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/b30ae738-c011-4adc-ab4e-94987868465a)
![image](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/9405e794-7e99-4472-a136-105728e6c800)
![image](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/ccf10677-a852-48ae-a2be-6985dec70e75)

Em seguida, vamos clicar em "Next".

![Tela 2 2 - IIS e FTP - tela 11](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/53c82980-f8d8-4a91-985b-c51a5d65143d)

Na oitava tela, clique em "Install".

![Tela 2 2 - IIS e FTP - tela 12](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/f83596aa-421a-455e-91cb-d6f540495456)

Aguarde o fim da instalação na tela "Results":

![Tela 2 2 - IIS e FTP - tela 13](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/618bb25e-a7f7-497b-87e2-62f7b68084cb)

Após terminar a instalação, click em "Close".

![Tela 2 2 - IIS e FTP - tela 14](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/dba5f9f9-ef6b-4230-a360-162e6e8d9961)

Para saber se o serviço está funcionando, vamos abrir o "Internet Explorer", digitar na URL o IP definido anteriormente e apertar "Enter" no teclado.
![Tela 2 2 - IIS e FTP - tela 15](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/326f91cc-720b-460c-9bdd-9ecea0ca721a)

# Configuração do Serviço de Informação da Internet (IIS) e FTP
Na tela inicial do Server Manager, click em "Tools" --> Internet Information Services (IIS) Manager.

![Tela 2 2 - IIS e FTP - tela 16](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/56ad9ac6-530c-4a26-b0d4-1eb6e360b502)

Após isso, vamos expandir as opções do servidor clicando no simbolo ">" do lado do nome do mesmo.

![Tela 2 2 - IIS e FTP - tela 17](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/bc5cbe83-12fc-459b-bcb8-bfdf49a83860)

E com isso temos acesso aos serviços logo abaixo de "SERVERIFMA Home".

![Tela 2 2 - IIS e FTP - tela 18](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/cc60527c-28a6-4003-9657-2da6f5587b9c)

Em Sites podemos adicionar um site clicando em "Sites" --> "Add Website..." e preenchendo o que se pede.

![Tela 2 2 - IIS e FTP - tela 19](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/063d2d14-c3dc-4f49-87e8-96f197b7b27c)
![Tela 2 2 - IIS e FTP - tela 20](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/0aeb3fc4-0e3d-4254-a174-874c155dc003)


Também podemos adicionar o FTP Site clicando em "Add FTP Site...".
![Tela 2 2 - IIS e FTP - tela 21](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/297aed65-e887-4d2a-8726-28a9a551ef19)
![Tela 2 2 - IIS e FTP - tela 23](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/4e397d84-9a02-406b-ba4d-9cd195a8be09)

Após clicar em "Ok", clicaremos em "Next".

![Tela 2 2 - IIS e FTP - tela 24](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/a19d7e89-35e6-450d-b9bf-22f5fc5272d3)

Na janela seguinte em "SSL" vamos marcar "No SSL", pois não temos um certificado, e clicar em "Next".

![Tela 2 2 - IIS e FTP - tela 25](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/a780ef8b-d7f5-4ca7-a019-4a5789418394)

Na janela "Authentication and Authorization Information" vamos fazer o seguinte:

Em "Authentication" marcaremos as duas opções.

Selecionaremos "All users" em "Authorization".

Em "Permissions" marcaremos as duas opções.

e, por fim, clicar em "Finish".

![Tela 2 2 - IIS e FTP - tela 26](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/5babc1a7-2e0c-4e5e-9b39-ae3a52b3fb77)

Podemos configurar o "FTP Authorization Rules" clique no mesmo em "SERVERIFMA Home".

![Tela 2 2 - IIS e FTP - tela 27](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/a21e8017-bbd2-42b7-b4f1-53948e6ccc56)

Em seguida, você pode clicar em "Add Allow Rule..." para configurar as regras de permissão.

![Tela 2 2 - IIS e FTP - tela 28](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/830332d9-817b-45c3-8b48-dc8d78f47682)

![Tela 2 2 - IIS e FTP - tela 29](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/e4f33327-8bab-4a68-b9d6-d8e4fd17b987)

ou clicar em "Add Deny Rule..." para configurar as regras de negação.

![Tela 2 2 - IIS e FTP - tela 30](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/011a0def-8e5e-4fea-97a9-5ee9cbc9d0e4)

![Tela 2 2 - IIS e FTP - tela 31](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/b30ca6bd-4c2f-4876-a003-df131355aae0)

Também podemos configurar o "IP Address and Domain Restrictions" clique no mesmo em "SERVERIFMA Home".

![Tela 2 2 - IIS e FTP - tela 32](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/dd8ee4ce-99ae-4a07-81f9-da4d50c20755)

Em seguida, você pode clicar em "Add Allow Entry..." para configurar as regras de permissão de IP.
![Tela 2 2 - IIS e FTP - tela 33](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/7b812919-9d9c-48df-9f5e-dba2288a3d21)

![Tela 2 2 - IIS e FTP - tela 34](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/87860811-dcce-4473-bba6-71b9daeff7fb)

ou clicar em "Add Deny Entry..." para configurar as regras de bloqueio de IP.

![Tela 2 2 - IIS e FTP - tela 35](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/68f4d9ee-ab91-4a5b-bf5e-0425315296b4)
![Tela 2 2 - IIS e FTP - tela 36](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/68a6fd1c-8b97-46c1-a5c0-766b75c5f931)













































[:arrow_up: Ir para o topo](https://github.com/ciceroalvesti/windowsserver2016/wiki/2-%E2%80%90-Servi%C3%A7o-de-Informa%C3%A7%C3%A3o-da-Internet-(IIS)-e-FTP-%E2%80%90-Windows-Server-2016#instala%C3%A7%C3%A3o-do-servi%C3%A7o-de-informa%C3%A7%C3%A3o-da-internet-iis-e-ftp)