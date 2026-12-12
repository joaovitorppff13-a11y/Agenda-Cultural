# Agenda Cultural SP

Um site que reúne em um só lugar os principais eventos culturais de São Paulo,
para quem mora na cidade e quer encontrar programação cultural — especialmente
gratuita ou de baixo custo — sem precisar visitar vários sites.

## Objetivo

Este é um **projeto de estudo**. Com ele, quero aprender na prática:

- **Coleta de dados web** com Python (HTTP, requisições e raspagem ética)
- **Banco de dados**: modelagem e SQL com PostgreSQL
- **Análise de dados** com Power BI

Em etapas futuras, o projeto também terá uma API e um front-end em React + TypeScript.

## MVP (primeira versão)

- Coleta de eventos de **uma única fonte**, a ser definida após a análise das fontes
- Script de coleta executado manualmente
- Eventos armazenados em um banco PostgreSQL

### Fora do escopo por enquanto

- Login de usuários
- Coleta automática (agendada)
- Busca e filtros
- Coleta das demais fontes (entram depois que o piloto funcionar)

## Fontes previstas

- Sesc São Paulo — (link)
- Centro Cultural São Paulo (CCSP) — (link)
- Centro Cultural Banco do Brasil (CCBB) — (link)
- Cinemateca Brasileira — (link)
- Instituto Moreira Salles (IMS) — (link)
- CINUSP — (link)

## Boas práticas de coleta

- Respeitar o `robots.txt` e os termos de uso de cada site
- Fazer poucas requisições, com intervalo entre elas, identificando o projeto no User-Agent
- Guardar apenas as informações essenciais dos eventos e sempre linkar para a página original

## Estrutura do projeto

- `coleta/` — scripts que buscam os eventos nas fontes
- `dados/` — scripts SQL (criação de tabelas e consultas)
- `docs/` — documentação e anotações do projeto
