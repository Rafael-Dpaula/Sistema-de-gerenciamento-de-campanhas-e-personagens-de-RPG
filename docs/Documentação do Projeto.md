# Documentação do Projeto
## Índice

1. [Descrição e delimitação do escopo](#1-descrição-e-delimitação-do-escopo)
   - [1.1. Descrição do sistema](#11-descrição-do-sistema)
   - [1.2. Delimitação do escopo](#12-delimitação-do-escopo)

2. [Análise do projeto](#2-análise-do-projeto)
   - [2.1. Levantamento de requisitos](#21-levantamento-de-requisitos)
   - [2.2. Diagrama de Casos de Uso](#22-diagrama-de-casos-de-uso)
   - [2.3. Documentação do diagrama de Casos de Uso](#23-documentação-do-diagrama-de-casos-de-uso)

3. [Fase de Projeto](#3-fase-de-projeto)
   - [3.1. Diagrama de Classes Conceitual](#31-diagrama-de-classes-conceitual)
   - [3.2. Diagrama de Classes de Domínio](#32-diagrama-de-classes-de-domínio)
   - [3.3. Diagrama de Estado de Máquina](#33-diagrama-de-estado-de-máquina)

4. [Protótipo do projeto](#protótipo-do-projeto)
   - [Mapa do site](#mapa-do-site-detalhando-a-estrutura-de-navegação-do-protótipo)
   - [4.1 Fluxo de utilização do protótipo (prints)](#41-fluxo-de-utilização-do-protótipo-prints)
      - [Autenticação](#autenticação)
      - [Menu principal](#menu-principal)
      - [Gerenciamento de personagens](#gerenciamento-de-personagens)
      - [Campanhas — participante](#campanhas--participante)
      - [Campanhas — mestre](#campanhas--mestre)
      - [Mapas](#mapas)
      - [Rolagem de dados](#rolagem-de-dados)
      - [Configurações](#configurações)

# 1. Descrição e delimitação do escopo

## 1.1. Descrição do sistema

O sistema proposto consiste em uma plataforma digital para gerenciamento de personagens e campanhas de RPG de mesa, inicialmente voltada ao sistema de regras Dungeons & Dragons (D&D). Seu objetivo é centralizar as informações dos jogadores, personagens e campanhas, além de disponibilizar ferramentas básicas para auxiliar na realização das sessões.

A plataforma permitirá que cada usuário possua uma conta própria, à qual estarão associados seus personagens e as campanhas que administra como mestre. Os usuários também poderão participar de campanhas administradas por outros mestres, vinculando seus personagens às respectivas mesas de jogo.

O gerenciamento de personagens será uma das principais funcionalidades do sistema, permitindo criar, consultar e atualizar fichas com atributos, habilidades, equipamentos e outras informações relevantes. A plataforma também permitirá o gerenciamento de personagens controlados pelo mestre, como inimigos e criaturas encontrados durante as aventuras, possibilitando sua utilização nas sessões.

Além disso, o sistema contará com recursos básicos para a condução das partidas, incluindo a visualização e manipulação de mapas, rolagens de dados e cálculos automáticos relacionados às regras do jogo. Esses recursos têm como finalidade facilitar a consulta de informações e reduzir a necessidade de realizar manualmente determinadas operações durante as sessões.

O sistema distinguirá as permissões de jogadores e mestres, oferecendo funcionalidades adequadas às responsabilidades de cada perfil. Enquanto os jogadores poderão administrar seus próprios personagens e participar das campanhas às quais estiverem vinculados, os mestres terão recursos adicionais para organizar suas campanhas, administrar personagens sob seu controle e preparar os elementos necessários para a realização das sessões.
## 1.2. Delimitação do escopo

O escopo inicial do projeto será restrito ao gerenciamento de campanhas e personagens de Dungeons & Dragons. O desenvolvimento será focado na modelagem de um sistema que proporcione as principais necessidades de jogadores e mestres, priorizando a organização das informações e a automatização de operações recorrentes durante as partidas.

As funcionalidades contempladas pelo sistema serão:

- **Gerenciamento de contas:** criação e acesso a contas individuais, com associação dos personagens e das campanhas administradas por cada usuário.
- **Gerenciamento de personagens:** criação, consulta e edição de fichas, incluindo atributos, habilidades, equipamentos e demais informações previstas para o escopo inicial.
- **Vinculação de personagens a campanhas:** associação dos personagens dos jogadores às campanhas das quais participam.
- **Gerenciamento de campanhas e mesas:** criação e administração de campanhas pelos mestres, incluindo a organização dos jogadores e personagens participantes.
- **Gerenciamento de personagens controlados pelo mestre:** criação e administração de inimigos e outras criaturas, utilizando uma estrutura de personagem que permita registrar suas características e informações relevantes.
- **Gerenciamento de mapas:** disponibilização de mapas para utilização nas sessões, com recursos básicos de visualização e manipulação dos elementos.
- **Rolagem de dados:** ferramenta para realizar rolagens dos dados utilizados nas mecânicas do sistema.
- **Cálculos automáticos:** cálculo de valores derivados das fichas e das regras contempladas, reduzindo a necessidade de operações manuais.
- **Ferramentas básicas para sessões:** disponibilização dos recursos mínimos necessários para apoiar a realização de uma partida, respeitando as permissões de jogadores e mestres.

# 2. Análise do projeto

## 2.1. Levantamento de requisitos
> Documento detalhando cada requisito levantado e sua finalidade para estruturação e desenvolvimento do projeto.

[Requisitos do sistema](./documentacoes/Requisitos_GerenciadorRPG.pdf)

## 2.2. Diagrama de Casos de Uso
![Diagrama de casos de Uso](./diagramas/diagrama-de-caso-uso.svg)

## 2.3. Documentação do diagrama de Casos de Uso
> Documentação completa descrevendo em detalhes a responsabilidade e funcionalidade de cada caso de uso representado pelo diagrama.

+ [Documentação do diagrama](./documentacoes/DocumentacaoCasoUsoRPG.pdf)
> Documentação separada de cada caso de uso detalhado.
+ [Documentação UC01](./documentacoes/caso_UC01.docx.pdf)
+ [Documentação UC02](./documentacoes/caso_UC02.docx.pdf)
+ [Documentação UC03](./documentacoes/caso_UC03.docx.pdf)
+ [Documentação UC04](./documentacoes/caso_UC04.docx.pdf)
+ [Documentação UC05](./documentacoes/caso_UC05.docx.pdf)
+ [Documentação UC06](./documentacoes/caso_UC06.docx.pdf)
+ [Documentação UC07](./documentacoes/caso_UC07.docx.pdf)
+ [Documentação UC08](./documentacoes/caso_UC08.docx.pdf)
+ [Documentação UC09](./documentacoes/caso_UC09.docx.pdf)
+ [Documentação UC10](./documentacoes/caso_UC10.docx.pdf)
+ [Documentação UC11](./documentacoes/caso_UC11.docx.pdf)

# 3. Fase de Projeto

## 3.1. Diagrama de Classes Conceitual
> Diagrama conceitual detalhando a estrutura lógica e responsabilidades das classes

![Diagrama de classes conceitual](./diagramas/diagrama-classes-conceitual.svg)

## 3.2. Diagrama de Classes de Domínio
> Diagrama de domínio detalhando as funcionalidades e operações de cada classe

![diagrama](./diagramas/diagrama-classes-dominio.svg)

## 3.3. Diagrama de Estado de Máquina
> Diagrama que detalha os estados da classe Personagem

![diagrama](./diagramas/diagrama-estado-maquina-personagem.svg)

> Diagrama que detalha os estados da classe Campanha

![diagrama](./diagramas/diagrama-estado-maquina-campanha.svg)

# 4. Protótipo do projeto
Protótipo demonstrativo mockup visual do projeto destacando suas funcionalidades

###### Mapa do site detalhando a estrutura de navegação do protótipo
![mapa do site](./prototipo/mapa-site.svg)

> - [Site HTML protótipo](https://rafael-dpaula.github.io/Sistema-de-gerenciamento-de-campanhas-e-personagens-de-RPG/prototipo/)
> - [Código Fonte(Source) do protótipo](./prototipo/index.html)

# 4.1. Fluxo de utilização do protótipo (prints)

A seguir, as telas do protótipo organizadas de acordo com o fluxo de utilização de cada funcionalidade do sistema.

### Autenticação

> Tela inicial de login, onde o usuário acessa sua conta com e-mail e senha.

![Login](./prototipo/screenshots/login.png)

> Cadastro de nova conta para novos aventureiros.

![Registro](./prototipo/screenshots/registrar.png)

### Menu principal

> Dashboard após o login, com resumo de personagens e campanhas, acesso rápido e aventuras recentes.

![Menu principal](./prototipo/screenshots/menu-principal.png)

### Gerenciamento de personagens

> Lista de personagens do usuário, com busca e criação de novos personagens.

![Personagens](./prototipo/screenshots/personagens.png)

> Formulário de criação de personagem, com nome, raça, classe, nível e pontos de vida.

![Novo personagem](./prototipo/screenshots/novo-personagem.png)

> Ficha de personagem, com atributos, informações gerais e pontos de vida.

![Ficha de personagem](./prototipo/screenshots/ficha-personagem.png)

> Edição da ficha de personagem.

![Ficha em edição](./prototipo/screenshots/ficha-edicao.png)

### Campanhas — participante

> Lista das campanhas em que o usuário participa como jogador.

![Participações](./prototipo/screenshots/participacoes.png)

> Acesso à campanha em que o usuário é jogador.

![Acessar campanha](./prototipo/screenshots/acessar-campanha.png)

### Campanhas — mestre

> Lista das campanhas administradas pelo usuário como mestre, com opção de criar novas.

![Mestragens](./prototipo/screenshots/mestragens.png)

> Formulário de criação de nova campanha, com nome e descrição.

![Criar campanha](./prototipo/screenshots/criar-campanha.png)

> Página de detalhes e administração da campanha selecionada.

![Detalhes da campanha](./prototipo/screenshots/detalhes-campanha.png)

> Gerenciamento dos participantes e NPCs da campanha, com filtros por tipo.

![Lista de participantes](./prototipo/screenshots/lista-participantes.png)

> Menu para adicionar um personagem de jogador ou NPC à campanha.

![Adicionar participante](./prototipo/screenshots/adicionar-personagem.png)

### Mapas

> Gerenciamento dos mapas da campanha, com envio de novas imagens.

![Gerenciar mapas](./prototipo/screenshots/gerenciar-mapas.png)

> Mapa interativo da aventura, com marcadores arrastáveis de personagens e NPCs.

![Mapa](./prototipo/screenshots/mapa.png)

### Rolagem de dados

> Ferramenta de rolagem de dados (D4 a D100), com quantidade e modificador.

![Dados](./prototipo/screenshots/dados.png)

### Configurações

> Configurações da conta do usuário.

![Configurações](./prototipo/screenshots/configuracoes.png)
