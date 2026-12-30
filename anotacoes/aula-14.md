# Aula 14 — Criação do Banco de Dados e Usuário do GLPI

## Objetivo
Criar o banco de dados **GLPI** e um usuário dedicado com privilégios restritos apenas a esse banco, validando o acesso pelo phpMyAdmin.

## O que foi feito e comandos principais

1. **Criação do banco de dados:**
   ```sql
   CREATE DATABASE glpi;
   SHOW DATABASES;
   ```

2. **Criação do usuário dedicado:**
   ```sql
   CREATE USER 'glpi'@'localhost' IDENTIFIED BY 'SUA_SENHA';
   ```

3. **Teste inicial no phpMyAdmin:**
   Saí do painel e fiz login com o novo usuário `glpi`. O acesso funcionou, mas o banco `glpi` ainda não aparecia porque o usuário não tinha privilégios concedidos.

4. **Concessão de privilégios:**
   ```sql
   GRANT ALL PRIVILEGES ON glpi.* TO 'glpi'@'localhost';
   FLUSH PRIVILEGES;
   ```

5. **Validação:**
   Atualizei a página do phpMyAdmin logado como `glpi` e confirmei que o banco `glpi` passou a aparecer corretamente.

## Evidências
[Usuário glpi com acesso ao banco glpi no phpMyAdmin](/imagens/aula-14-glpi.png)

## Dificuldades e aprendizado
Entendi na prática a diferença entre **criar um usuário** e **conceder privilégios**: só depois de usar `GRANT ALL PRIVILEGES ON glpi.*` e `FLUSH PRIVILEGES` é que o usuário `glpi` passou a ter acesso ao banco `glpi`.
