# Aula 12 — Instalação e Segurança do MariaDB

## Objetivo
Instalar o servidor e o cliente **MariaDB** (compatível com MySQL), validar o serviço, aplicar as configurações iniciais de segurança e acessar o banco de dados pelo terminal.

## O que foi feito e comandos principais

1. **Instalação do MariaDB (servidor e cliente):**
   ```bash
   sudo apt install mariadb-server mariadb-client -y
   ```

2. **Verificação do status do serviço:**
   ```bash
   sudo systemctl status mariadb
   ```

3. **Configuração de segurança do banco de dados:**
   Durante a aula foi indicado `sudo mysql_secure_installation`, mas não funcionou na minha versão. Pesquisando, descobri que a partir da versão **10.5.2** do MariaDB o comando utilizado é:
   ```bash
   sudo mariadb-secure-installation
   ```
   Nele configurei a senha do banco e as opções de segurança recomendadas.

4. **Acesso ao banco de dados:**
   ```bash
   sudo mysql -u root -p
   ```
   Em seguida, testei alguns comandos SQL básicos dentro do prompt do MariaDB.

## Evidências
> Se tirar um print do status do MariaDB ou do acesso ao banco, salve em `imagens/` e descomente a linha abaixo:

 ![Acesso ao MariaDB pelo terminal](/imagens/aula-12-mariadb-e-mysql.png)

## Dificuldades e aprendizado
O comando `sudo mysql_secure_installation` apresentado na aula não funcionou no meu ambiente. Pesquisei e descobri que nas versões mais recentes do MariaDB (a partir da 10.5.2) o comando correto é `sudo mariadb-secure-installation`. Aprendi na prática a importância de consultar documentação/pesquisar quando um comando antigo muda de versão.
