## Instalação do Serviço DHCP

Para instalar o serviço, no "Server Manager", clique em "Manage" --> "Add Roles and Features".

![Tela 4 0 - DHCP - tela 1](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/72c0c475-db1a-463b-a534-951648c53e57)

Em "Installation type" clique em "Next >".

![Tela 4 0 - DHCP - tela 2](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/d4e2ca93-e655-4bd8-9833-b2bc6d85ffb4)

Em "Server Selection" clique em "Next >".
![Tela 4 0 - DHCP - tela 3](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/417e202f-54e7-410d-b980-7e5ad33406c8)

Em "Server Roles" marque a caixa do "DHCP Server".
![Tela 4 0 - DHCP - tela 4](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/73811da6-d7e8-4493-a269-227c4c6e6ae0)

Depois clique em "Add Features".

![Tela 4 0 - DHCP - tela 5](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/53fb8b18-ed07-4e44-af58-fbcd3f2ed6ad)

Em seguida, clique em "Next >".

![Tela 4 0 - DHCP - tela 6](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/0ec16e0c-819f-4dca-ae3e-b513d2ba5260)

Em "Features" clique em "Next >".

![Tela 4 0 - DHCP - tela 7](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/36a81b04-0bfb-47c2-bca2-e4d190b4918d)

Em "DHCP Server" clique em "Next >".

![Tela 4 0 - DHCP - tela 8](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/93ec6cad-6847-46e2-969e-baa9aa8687f6)

Em "Confirmation" clique em "Install".

![Tela 4 0 - DHCP - tela 9](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/32b51749-8da7-43d9-8005-a7fd09b19a52)

Aguarde a instalação em "Results".
![Tela 4 0 - DHCP - tela 10](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/0524906b-7b21-4516-ad4d-877151b9c661)

Após instalar, clique em "Complete DHCP configuration".
![Tela 4 0 - DHCP - tela 11](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/74617089-724f-4c90-aebf-392a3be0cb82)

Em "Description" clique em "commit".
![Tela 4 0 - DHCP - tela 12](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/b16e0b94-7650-405d-bf49-a0264f319d7b)

Em "Summary" clique em "Close".

![Tela 4 0 - DHCP - tela 13](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/b23f0a63-831e-4343-8737-d9ca631acbf9)

Em "Results" clique em "Close".

![Tela 4 0 - DHCP - tela 14](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/60ec8cc5-ee32-4c2e-8f97-933adbcac4e9)

E podemos observar o DHCP instalado no "Server Manager".

![Tela 4 0 - DHCP - tela 15](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/f9079376-2a4b-4085-abb2-4bd05ecb7531)

## Configuração do Serviço DHCP

Para configurar o DHCP, primeiramente no "Server Manager", clique em "Tools" --> "DHCP".

![Tela 4 0 - DHCP - tela 16](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/0c0eb7cc-6786-4aff-a0c7-37384ad20b6d)

Expanda o servidor e o "IPv4", clique com o botão direito do mouse em cima de "IPv4", depois clique em "New Scope...".

![Tela 4 0 - DHCP - tela 17](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/d47e6545-9731-4738-938b-6599b137aa29)

Nessa tela clique em "Next >".

![Tela 4 0 - DHCP - tela 18](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/38537580-c132-4426-b315-4f6f7efaf4b4)

Dê um nome e, se preferir, adicione uma descrição.

![Tela 4 0 - DHCP - tela 19](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/812120eb-7e42-4b17-b1b7-ff2ba6370441)

Adicione um intervalo de IP, sendo que o início fica em "Start IP address:" e o fim fica em "End IP address:", depois disso clique em "Next >".
![Tela 4 0 - DHCP - tela 20](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/1f2805ec-508a-4d3f-ac9a-76b9010dc226)

Aquí você pode excluir um intervalo do intervalo previamente definido, onde o início fica em "Start IP address:" e o fim fica em "End IP address:", depois de preencher clique em "Add".

![Tela 4 0 - DHCP - tela 21](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/009291dd-f8b3-4425-9e1b-630281862033)

Depois disso clique em "Next >".

Depois disso clique em "Next >".

Depois disso clique em "Next >".
Até chegar na tela de Router (Default Gateway)
Aquí definimos o Gateway Padrão inserindo-o em "IP address" e clicando em "Add"e depois em Next
![Tela 4 0 - DHCP - tela 22](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/0be97f20-f81f-4513-9785-284986145aa5)

Nessa janela podemos definir o IP do servidor DNS, usaremos o que já nos foi dado, e clique em "Next >".

![Tela 4 0 - DHCP - tela 23](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/b40c103f-1d42-47e4-b7bd-099faae9a082)

Próxima janela clica em Next, e na próxima também, e por último em Finish.

Pronto agora podemos visualiza-lo, já configurado.

![Tela 4 0 - DHCP - tela 24](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/073b97a6-299a-4422-ae09-0cb7211738e4)



[:arrow_up: Ir para o topo](https://github.com/ciceroalvesti/windowsserver2016/wiki/1.0-%E2%80%90-Instala%C3%A7%C3%A3o-e-Primeiros-Passos-%E2%80%90-Windows-Server-2016#cria%C3%A7%C3%A3o-da-m%C3%A1quina-virtual)




















