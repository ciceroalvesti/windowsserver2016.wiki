## Instalação do Active Directory (AD DC)

Para instalar, vamos clicar em "Manage" --> "Add Roles and Features".

![Tela 5 0 - AD - tela 1](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/760f0721-edb9-4e52-a2e6-841c86b0b852)

Clique em "Next >".
![Tela 5 0 - AD - tela 2](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/58296c7f-6825-4f7a-a8d2-b4b54ba3ff5c)

Clique em "Next >".

![Tela 5 0 - AD - tela 3](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/79cd0805-b205-4de3-86dd-51746ba080cd)

Marque a caixa do "Active Directory Domain Services".

![Tela 5 0 - AD - tela 4](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/d5bfcd7c-f2bb-4152-b6c1-d02f365e68ac)

Clique em "Add Features".

![Tela 5 0 - AD - tela 5](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/b0808b8d-3b92-4e3d-8276-be69af6d0c6f)

E clique em "Next >".

![Tela 5 0 - AD - tela 6](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/ba5e4497-1f1d-4cc1-96d9-322fbc8313e7)

Clique em "Next >".

![Tela 5 0 - AD - tela 7](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/b382969d-6d8e-42ab-8151-b5a4430e074c)

"Next >" novamente.

![Tela 5 0 - AD - tela 8](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/511253de-c685-4d6b-868b-346c190c3816)

Agora "Install".

![Tela 5 0 - AD - tela 9](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/2880e4c4-5d3d-4ca8-9606-22867a7dcaf3)

Aguarde a instalação concluir, ao finalizar, clique em "Promote this server to a domain controller".

![Tela 5 0 - AD - tela 10](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/353e4d5a-b43d-4e8c-aa38-75a2564d3cf7)

Em "Deployment Configuration", clique em "Add a new forest", acrescente um root domain name e clique em Next

![Tela 5 0 - AD - tela 11](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/41247dac-0536-4eac-b48d-15587f25bcea)

Em "Domain Controller Options" crie uma senha em "Password:" e a repita em "Confirm password:", depois clique em "Next >".
![Tela 5 0 - AD - tela 12](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/3d50ee5f-b6f0-4a1a-9238-cef1022e43f3)

"Next >" novamente na próxima tela(DNS OPTIONS) e nas outras duas também.
Next também na tela de Review Options
Aguarde o término da checagem na tela de PreRequisites Check 
E clique em "Install".

![Tela 5 0 - AD - tela 13](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/4bedf3e7-9030-46a0-966c-f7c58a6c9abd)

Aguarde a instalação.

![Tela 5 0 - AD - tela 14](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/caf7ea14-58a5-4a04-9b77-25a5281a7509)

Após o término da instalação e clicar em "Close", espere a máquina reiniciar.
Após reiniciar o AD DS estará instalado.

## Configuração do Active Directory (AD DC)

### Criação de Um Novo Host
Para começar, devemos ir em "Tools" --> "DNS".

![Tela 5 0 - AD - tela 15](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/7a9738ee-2b60-481b-bb19-21c8f820b8ae)

Vamos clicar no servidor.
Expandir o "Forward Lookup Zones".
Clicar com o botão direito do mouse em cima do mesmo e clicar em "New Host (A or AAAA)...".

![Tela 5 0 - AD - tela 16](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/42f6d2e8-fdca-4f98-bcc5-c25b3dfe1a3a)

Dê um nome e um ip ao Host e depois clique em Add Host. depois em Ok e depois em Done.

![Tela 5 0 - AD - tela 17](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/cf92867b-42fc-4a36-976d-e343ea16f464)

Pronto, Host criado.
![Tela 5 0 - AD - tela 18](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/88596b0b-fdc2-4dcc-b5a2-626a29b7c529)

### Criação de Unidades Organizacionais

Primeiramente, vamos clicar em "Tools" --> "Active Directory Users and Computers".

![Tela 5 0 - AD - tela 19](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/65a37553-b9c3-4e45-8c5a-f7b021f7755f)

Agora vamos clicar com o botão direito do mouse no nome criado durante a instalação, ir em "New" e clicar em "Organizational Unit".

![Tela 5 0 - AD - tela 20](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/9d19d1ec-5db4-4bfb-9042-59bd78554976)

Crie um nome a unidade.

![Tela 5 0 - AD - tela 21](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/903bcf96-2ede-4ff7-90ff-e8ec3baa7d4f)

Criamos duas unidades de exemplo: Financeiro e TI

![Tela 5 0 - AD - tela 22](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/9ce579cd-2c7d-43e9-af01-c889e2511f4a)

Agora vamos criar novos usuários, para isso vamos clicar com o botão direito do mouse na unidade recém criada e desejada, ir em "New" e clicar em "User".

![Tela 5 0 - AD - tela 23](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/6e877efd-6f93-4ce9-9349-c70e16ea390a)

Preenchemos os campos abaixo e clicamos em "Next >".

![Tela 5 0 - AD - tela 24](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/4a18194d-b8a8-4b7d-a984-a7cbd123d98f)

Agora vamos criar uma senha e confirmá-la, depois vamos clicar em "Next >".

![Tela 5 0 - AD - tela 25](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/1c09f5a2-4314-4827-a3c5-0d6f6b9bd774)

E Depois em "Finish".

E podemos observar o usuário criado.

![Tela 5 0 - AD - tela 26](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/3b13ac4f-edb4-4247-8103-0a6f6743a613)

### Criação das Políticas de Grupo
Na tela inicial do "Server Manager", vamos clicar em "Tools" --> "Group Policy Management".

![Tela 5 0 - AD - tela 27](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/2e4eddeb-7107-4296-b91d-bb7022431925)

Vamos expandir o forest, o Domains, e o nome Criado durante a instalação

![Tela 5 0 - AD - tela 28](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/0182a667-70c5-4ca0-93a7-d1df423aa539)

Clicar com o botão direito do mouse, na unidade de interesse, e clicar em "Create a GPO in this domain, and Link it here...".
![Tela 5 0 - AD - tela 29](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/581c7def-5d53-47e4-970d-8f237f5575a3)

Dê um nome a política de grupo e clique em "OK".

![Tela 5 0 - AD - tela 30](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/fd066bf2-9e57-4460-b21e-fc93fd0e66b2)

Clique com o botão direito do mouse na política recém criada, e clique em "Edit...".

![Tela 5 0 - AD - tela 31](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/16c392a7-4bf7-4912-96a4-417a830a84ab)

Agora vamos expandir o "Policies" e o "Administrative Templates:".
Expandir o "Network" e clicar em "Network Connections".

![Tela 5 0 - AD - tela 32](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/fe62260a-d4d5-456f-aa47-b432a7f13f96)

Agora podemos ver inúmeras funções que podemos habilitar.
Vamos clicar em "Ability to enable/disable a LAN connection" para habilitá-la.

![Tela 5 0 - AD - tela 33](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/d604f9f7-11da-42f6-8462-54d5f3a80ba6)

Aquí vamos clicar em "Enabled" e depois em Apply e depois em Ok
![Tela 5 0 - AD - tela 34](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/3f8204d8-6c9c-4244-85b9-c7db324850c4)

Pronto, podemos notar que a função foi habilitada.
![Tela 5 0 - AD - tela 35](https://github.com/ciceroalvesti/windowsserver2016/assets/168804912/e08ae7b8-479f-4c91-9688-65a8453f6b18)


[:arrow_up: Ir para o topo](https://github.com/ciceroalvesti/windowsserver2016/wiki/1.0-%E2%80%90-Instala%C3%A7%C3%A3o-e-Primeiros-Passos-%E2%80%90-Windows-Server-2016#cria%C3%A7%C3%A3o-da-m%C3%A1quina-virtual)








































[:arrow_up: Ir para o topo](https://github.com/ciceroalvesti/windowsserver2016/wiki/5-%E2%80%90-Active-Directory-(AD-DC)-%E2%80%90-Windows-Server-2016#instala%C3%A7%C3%A3o-do-active-directory-ad-dc)


