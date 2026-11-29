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

# Protótipo do projeto
Protótipo demonstrativo mockup visual do projeto destacando suas funcionalidades

> - [Site HTML protótipo](/prototipo/arconte.html)
