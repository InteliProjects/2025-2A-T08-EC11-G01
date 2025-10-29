---
sidebar_position: 4
title: Proposta de Arquitetura do Sistema
---

# Proposta de Arquitetura do Sistema

&emsp;A definição da arquitetura é um passo muito importante para o desenvolvimento de uma solução, sendo responsável por guiar o desenvolvimento e utilização do sistema produzido. Após as conversas iniciais com a Carol da Sauá Consultoria Ambiental, está claro que além de uma boa experiência para o usuário do aplicativo com uma vizualização dos dados colhidos pelas coleiras rastreadoras, é de extrema importância que o sistema seja escalável, assim, necessitando de uma arquitetura que comporte um grande volume de dados de maneira assíncrona.

Desta forma, a representação da  proposta de arquitetura a seguir foi pensada para suprir esta necessidade:

## Diagrama da Arquitetura

<div align="center">![Arquitetura inicial](../../static/img/sprint1/fluxo_comp.png)</div>

### Blocos

&emsp;Para entendermos esta propsta de arquitetura, devemos compreender tanto o que cada bloco representa quanto as conexões. Assim, os blocos são:

1. **Coleiras rastreadoras**
    - **Função**: coletar dados de posição (latitude, longitude e altura) dos animais estudados, sem restringir os movimentos do animal. 
    - **Descrição**: uma coleira com bateria de longa duração e componentes IoT para o envio de dados.

2. **Torres / roteadores de sinal**
    - **Função**: colher as informações que estão nas coleiras dos animais quando eles estiverem próximos e fornecer dados sobre temperatura e umidade local. 
    - **Descrição**: torres que ficam espalhadas na área estudada que utilizam de sinal 2G e se conectam com as coleiras dos animais.

3. **Servidor**
    - **Função**: armazenar, processar e disponibilizar os dados colhidos pelas torres para a aplicação web. 
    - **Descrição**: um serviço composto por uma API e um banco de dados o qual serve como base para a aplicação web, permitindo fazer o controle de usuários, exportar os dados em um padrão solicitado e orquestrar o fornecimento de dados entre os outros componentes da arquitetura.

3. **Dashboard**
    - **Função**: apresentar os dados e análises relevantes geradas pelo servidor de maneira intuitiva e interativa.
    - **Descrição**: um website com gráficos que utilizam os dados colhidos e um mapa que permite filtrar o caminho percorrido por cada animal, mostrando seu movimento e áreas de alta movimentação.

### Conexões

&emsp;Após entendermos os blocos presentes na arquitetura, precisamos compreender o que suas conexões representam. Dessa maneira, as conexões são:

1. **Coleira com Torre**
    - **Tipo**: infelizmente, como ainda não tivemos o acesso as coleiras, não sebemos exatamente o tipo de conexão que é utilizado, contudo, para uma solução duradoura e robusta, seria recomendável usar algum protocolo leve (ex: MQTT) com um sinal de frênquencia de 2.4G (ou 2G) por ter um custo energético menor para as coleiras e ter uma distância de comunicação útil maior do que outros tipos de comunicação.

2. **Torre com Servidor**
    - **Tipo**: para uma comunicação com um alto volume de dados como esta, seria interessante utilizar um sistema de filas para enviar pequenas parcelas dos dados constantemente e comunicar-se com webhooks (protocolo HTTP) para não sobrecarregar nenhum dos componentes.

3. **Servidor com Dashboard**
    - **Tipo**: por necessitar de um número menor de chamadas e um controle maior de acesso, é recomendável utilizar uma comunicação por requisições (protocolo HTTPS) para uma comunicação efetiva e segura.

### Tecnologias

&emsp;Para o desenvolvimento da solução, utilizaremos ferramentas e tecnologias diversas, mantendo sempre em mente os princípios base da solução: escalabilidade, segurança, interatividade e facilidade de utilização e interpretação. Portanto, as tecnologias (referentes as partes que desenvolveremos) as quais usaremos são:

1. **Servidor**
    - **MySQL**: um banco de dados de interação simples, seguro, altamente escalável e fácilmente prototipável.
    - **FastAPI**: framework de API em Python feito para alta carga de processamento e envio de dados com segurança.
    - **Pandas**: ferramenta em Python feita para processamento e manipulação de dados de fácil utilização e edição, boa para um volume alto de dados.
    - **SQLAlchemy**: ferramenta em Python que conecta a API e o banco de dados utilizando o padrão SQL

2. **Dashboard**
    - **React**: framework em JavaScript feito para o desenvolvimento de sites dinâmicos e interativos.
