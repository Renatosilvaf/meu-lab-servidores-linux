# Aula 15 — Criação do Banco, Usuário e Privilégios do GLPI via Interface Gráfica (phpMyAdmin)

## Objetivo
Reproduzir o processo da Aula 14 (criação do usuário `glpi`, criação do banco de dados `glpi` e concessão de privilégios), desta vez utilizando apenas a interface gráfica do **phpMyAdmin**.

## O que foi feito (passo a passo)

1. **Criação do usuário:**
   - Acessei **Contas de usuário** → **Adicionar conta de usuário**.
   - Defini o nome (`glpi`) e uma senha.
   - Testei o login no painel: o usuário já conseguia autenticar, mas ainda sem acesso a nenhum banco.

2. **Criação do banco de dados:**
   - Acessei **Bancos de dados** → **Criar banco de dados**.
   - Informei o nome `glpi`, selecionei a *collation* recomendada (legada) e cliquei em **Criar**.

3. **Concessão de privilégios ao usuário:**
   - Voltei em **Contas de usuário**, selecionei o usuário `glpi` e cliquei em **Editar privilégios**.
   - Na aba **Banco de dados**, escolhi o banco `glpi` e cliquei em **Executar**.
   - Marquei as permissões necessárias de **Dados** e **Estrutura** e salvei as alterações.

## Evidências
 [Privilégios do usuário glpi no phpMyAdmin](/imagens/aula-15-glpi-gui.png)

## Dificuldades e aprendizado
Comparei os dois caminhos para a mesma tarefa: na **Aula 14** fiz tudo via comandos SQL (`CLI`) e nesta aula fiz pela interface gráfica (`GUI`) do phpMyAdmin. Isso ajudou a entender que, por trás dos botões, o painel executa exatamente os mesmos comandos de criação e concessão de privilégios.
