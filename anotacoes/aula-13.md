# Aula 13 — Instalação e Configuração do phpMyAdmin

## Objetivo
Instalar o **phpMyAdmin** para gerenciar o banco de dados MariaDB/MySQL via navegador (GUI) e ajustar a autenticação do usuário `root` para permitir o acesso pelo painel.

## O que foi feito e comandos principais

1. **Instalação do phpMyAdmin:**
   ```bash
   sudo apt install phpmyadmin -y
   ```
   Durante a instalação, foi definida uma senha exclusiva para o phpMyAdmin e informada a senha do MariaDB/MySQL cadastrada na aula anterior.

2. **Primeiro teste no navegador:**
   Acessei `http://IP_DO_SERVIDOR/phpmyadmin`. O painel abriu normalmente, mas o login do `root` foi negado por conta da configuração padrão de segurança (que permite acesso apenas via linha de comando / CLI).

3. **Ajuste de autenticação via CLI:**
   Acessei o banco pelo terminal e verifiquei como o usuário `root` estava configurado:
   ```sql
   USE mysql;
   SHOW TABLES;
   SELECT Host, User, plugin, authentication_string FROM user;
   ```
   *(Nessa consulta, foi possível ver o motivo do bloqueio no acesso via navegador.)*

   Em seguida, alterei o método de autenticação do `root` e recarreguei os privilégios:
   ```sql
   ALTER USER 'root'@'localhost' IDENTIFIED VIA mysql_native_password USING PASSWORD('SUA_SENHA');
   FLUSH PRIVILEGES;
   ```

4. **Validação:**
   Após o ajuste, voltei ao navegador em `http://IP_DO_SERVIDOR/phpmyadmin` e o acesso ao painel foi liberado normalmente.

## Evidências
[Acesso ao phpMyAdmin pelo navegador](/imagens/aula-13-phpmyadmin.png)

## Observação de segurança
Em ambientes de produção, o ideal é evitar usar o usuário `root` diretamente no phpMyAdmin e criar um usuário específico com apenas as permissões necessárias.

## Dificuldades e aprendizado
Entendi por que o phpMyAdmin não aceita o login do `root` logo após a instalação e aprendi a inspecionar a tabela `user` do banco `mysql` para ajustar o método de autenticação com segurança usando `ALTER USER` e `FLUSH PRIVILEGES`.
