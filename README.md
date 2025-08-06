Passo a Passo — Criar Banco de Dados SQL no Azure
1️⃣ Acessar o Portal Azure
Vá para: https://portal.azure.com

Faça login com sua conta Microsoft.

2️⃣ Criar um Banco de Dados SQL
No menu lateral esquerdo, clique em Criar um recurso.

Pesquise por Banco de Dados SQL e selecione SQL Database.

Clique em Criar.

3️⃣ Configuração Básica
Assinatura → Escolha a assinatura que deseja usar.

Grupo de Recursos → Se não tiver, clique em Criar novo e dê um nome (ex: rg-sql-lab).

Nome do Banco de Dados → Escolha um nome único (ex: db-lab-azure).

Servidor → Clique em Criar novo.

Nome do Servidor → Nome único (ex: servidor-sql-lab).

Login de Administrador → Nome de usuário (ex: adminsql).

Senha → Digite e confirme.

Localização → Escolha uma região próxima (ex: Brazil South).

Camada de Preço → Clique em Configurar Banco de Dados e escolha Básico (mais barato para testes).

4️⃣ Configurações de Rede
Em Rede, escolha:

Método de Conexão → Acesso público.

Regras de Firewall → Marque Adicionar endereço IP do cliente atual (para permitir que seu PC acesse).

5️⃣ Revisar e Criar
Clique em Revisar + Criar.

Confirme se todas as configurações estão corretas.

Clique em Criar.

Aguarde a implantação terminar.

6️⃣ Conectar ao Banco de Dados
Você pode usar:

Azure Data Studio (gratuito)

SQL Server Management Studio (SSMS)

Portal Azure Query Editor (não precisa instalar nada)

Para conectar:

Abra a ferramenta escolhida.

Informe:

Servidor → nomedoservidor.database.windows.net

Usuário → administrador que você criou.

Senha → a senha configurada.

Clique em Conectar.

7️⃣ Testar
Rode um comando SQL simples para confirmar:

sql
Copiar
Editar
CREATE TABLE Teste (
    Id INT PRIMARY KEY IDENTITY(1,1),
    Nome NVARCHAR(50)
);

INSERT INTO Teste (Nome) VALUES ('Primeiro Registro');

SELECT * FROM Teste;
Se aparecer o registro, o banco está funcionando.
