# Aula 11 — Instalação e Configuração do Apache e PHP

## Objetivo
Instalar e configurar o servidor web **Apache** com suporte a **PHP**, liberar o acesso no firewall e validar o funcionamento pelo navegador usando o IP do servidor.

## O que foi feito
1. **Instalação do Apache e do PHP** no servidor Linux.
2. **Liberação da porta HTTP no firewall** (porta `80/tcp`) para permitir acesso externo à máquina virtual.
3. **Criação do arquivo `info.php`** no diretório raiz do servidor web (normalmente `/var/www/html/info.php`) com `<?php phpinfo(); ?>`.
4. **Teste de acesso** pelo navegador do computador host acessando `http://IP_DO_SERVIDOR/info.php`.

## Comandos principais utilizados

```bash
# sudo apt install apache2 -y
# sudo systemctl status apache2
# sudo ufw allow 80/tcp
# sudo ufw reload
```

## Evidências
![Página info.php acessada pelo navegador](/imagens/aula-11-info-php.png)

## Observação de segurança
Lembrete: o arquivo `info.php` exibe detalhes sensíveis do ambiente. Em servidores de produção, o ideal é **removê-lo** depois de validar que o PHP está funcionando.

## Dificuldades e aprendizado
> Não tive grandes bloqueios nesta aula. O principal aprendizado foi entender como o Apache e o PHP trabalham juntos e a importância de liberar a porta HTTP no firewall para conseguir
> acessar o servidor fora da VM.
