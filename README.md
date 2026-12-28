# meu-lab-servidores-linux

# Servidores Linux na Prática — Meu Diário de Laboratório

Repositório criado para documentar minha evolução prática na série **Servidores Linux na Prática** (Daniel Santos | Jornada TI).

- **Referência da série:** [Playlist no YouTube](https://www.youtube.com/watch?v=PSTaP4Nsgjk&list=PLX-2Ss2Z7fNiMcUyf-Yk9MB3byCBI6dvf)
- **Repositório base:** [danielsantos-ti/servidores-linux-na-pratica](https://github.com/danielsantos-ti/servidores-linux-na-pratica)

## Meu Ambiente
- **Sistema do computador (host):** Windows 10
- **Virtualizador:** VirtualBox (7.2.16)
- **Servidor Linux (VM):** Ubuntu Server (26.04)
- **Acesso remoto:** SSH / PuTTY

## Módulos Praticados
- [x] **01 — Preparação do ambiente e criação da VM**
- [x] **02 — Rede, IP fixo e acesso remoto (SSH/PuTTY)**
- [x] **03 — Ferramentas essenciais (`vim`, `curl`, `wget`, `net-tools`)**
- [ ] **04 — Pilha LAMP (Apache, PHP, MariaDB/MySQL, phpMyAdmin)**
- [ ] **05 — Implantação de aplicação (ex.: GLPI)**
- [ ] **06 — Documentação e boas práticas**

## O que aprendi até agora
> Primeiramente preparar o ambiente e agir de forma correta, utilizando Virtualbox e do Ubuntu Server 26.04 em seguida fazer o provisionamento dos recursos para então partir para a instalação do nosso Server, realizei o particionamento manual de maneira mais profissional e visando uma futura expansão de armazenamento, o proximo passo foi atualizar o sistema, configurar um ip fixo para o server, a instalação de algumas ferramentas e a configuração do firewall para que fosse possivel a comunicação remota com a ferramenta PUTTY, sempre fazendo um snapshot antes de qualquer alteração para garantir uma solução rápida de possiveis problemas de configuração.  
> (Durante essas praticas tive problemas com DNS, mas com algumas pesquisas logo descobri que a solução estaria na configuraçao do arquivo de configuração em /etc/netplan/)
> E esse foi um breve resumo sobre as práticas das aulas 01 a 10.
>
> ### Evidências (Aulas 01 a 10)
![Progresso das aulas 01 a 10](./imagens/progresso-aulas-01-a-10.png)

## Status do Progresso
- **Resumo geral:** Aulas 01 a 10 consolidadas acima.
- **Diário detalhado:** a partir da Aula 11, cada prática tem seu próprio arquivo na pasta [`anotacoes/`](./anotacoes).

## Índice das Anotações
- [Aula 11 — Instalação e Configuração do Apache e PHP](./anotacoes/aula-11.md) *✅*
- [Aula 12 — Instalação e Segurança do MariaDB](./anotacoes/aula-12.md) *✅*
