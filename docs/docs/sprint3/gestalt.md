---
sidebar_position: 1
title: Análise Gestalt
---

## Usabilidade

### Análise Gestalt

A análise Gestalt é uma corrente filosófica alemã sobre como percebemos o mundo, ou seja, como reconhecemos padrões e como os utilizamos para entender experiências complexas, separando nossa percepção em pelo menos 5 leis: similaridade, proximidade, pregnância (ou simplicidade), continuidade e fechamento. No design, utilizamos estas leis para analisar como um usuário perceberá a estrutura do que está sendo apresentado, assim, podemos fazer esta análise para o nosso wireframe.
Utilizaremos a imagem a seguir para fazer a análise:

<div align="center">

![Análise Gestalt](../../static/img/sprint3/Gestalt.png)

</div>

- **Similaridade:** No desenvolvimento do dashboard, agrupamos os elementos que possuem informações ou funções semelhantes para facilitar o entendimento da estrutura de utilização do dashboard.

- **Proximidade:** Utilizamos estruturas maiores para agrupar tipos de informação, separando a visualização de nosso dashboard em secções.


- **Pregnância:** Simplificamos a forma de visualizar o dashboard ao utilizarmos como princípio uma visualização de cima para baixo e da esquerda para a direita, assim, quando a visualização não ocupa um dos eixos completamente, ajustamos para que outra informação complementa o espaço vazio (ex: Informações sobre clima e Alertas da região).

- **Continuidade:** Com a visualização descrita acima, também geramos continuidade ao localizar as informações de maneira que os olhos de um usuário sempre percorrem no mesmo sentido.

- **Fechamento:** Da maneira que organizamos a informação nos dashboards, mesmo sem as caixas vermelhas presentes na imagem acima, o usuário consegue intuitivamente fazer a separação das informações com base nas posições dos elementos.


### Design de Interação

O design de interação é uma prática utilizada no desenvolvimento que foca na experiência de utilização do usuário com o produto e como este atinge objetivos ao utilizar este produto. Para entendermos como aplicamos o design de interação, primeiro devemos entender como o usuário irá interagir com o dashboard, assim, o desenvolvemos pensando nas interações desejadas no sistema: filtros, mapas, alertas e mudança de página.

- **Filtros:** Os filtros são botões drop down utilizados para restringir a informação apresentada no mapa e facilitar o entendimento dos dados presentes no banco de dados e o separam por espécie, indivíduo, área e período. Esta interação satisfaz os seguintes requisitos funcionais:
    - **RF04.** O sistema deve permitir a filtragem por animal específico (ID ou nome).
	- **RF05.** O sistema deve permitir a filtragem por período de tempo (data e hora).
    - **Feedback ao Usuário:**
        - **Visual:** Ao selecionar uma opção de filtro, os mapas e gráficos do dashboard são atualizados instantaneamente para refletir a nova seleção de dados. A opção de filtro selecionada fica destacada, para que o usuário saiba quais filtros estão ativos.

- **Mapas:** Os mapas interpretações dos dados de localização coletados que alteraram  a informação mostrada com base nos filtros, permitem o usuário é capaz de movimentar o mapa e alterar o tipo de visualização entre pontos de medição, rota de um indivíduo em um determinado período e mapa de calor da espécie. Eles foram criados pensando nos requisitos funcionais:
	- **RF01.** O sistema deve disponibilizar um mapa interativo para visualização da localização dos animais monitorados.
	- **RF02.** O sistema deve apresentar o histórico de deslocamento de cada animal em diferentes períodos (horas, dias ou semanas).
    - **RF03.** O sistema deve permitir a visualização de múltiplos animais simultaneamente no mapa.
    - **Feedback ao Usuário:**
        - **Visual:** Ao clicar e arrastar, o mapa se move de forma fluida. A mudança entre os tipos de visualização (pontos, rota, mapa de calor) é instantânea, e o botão correspondente à visualização ativa fica destacado para indicar a seleção atual do usuário.	

- **Alertas:** Os alertas são áreas drop down que separam os alertas por tipo (áreas com condições climáticas preocupantes, animais em zonas de risco e animais com problema na localização) para facilitar na visualização destes alertas e mudar o foco do usuário para o último alerta registrado. Esta interação dos alertas resolve os seguinte requisitos funcional do projeto:
	- **RF09.** O sistema deve gerar alertas automáticos em caso de deslocamento anômalo, inatividade ou entrada em áreas de risco.
    - **RF10.** O sistema deve permitir a consulta aos alertas no painel do usuário.
    - **Feedback ao Usuário:**
        - **Visual:** Novos alertas são destacados com uma cor vibrante e um ícone de aviso para chamar a atenção do usuário.  Ao clicar em um alerta específico na lista, o usuário tem acesso a mais informações sobre o evento e sobre o animal destacado.

- **Mudança de página:** A mudança de página é um botão de interação simples nativa do Power BI a qual permite desenvolver um dashboard com mais de uma página, ajudando a melhorar a estruturação das visualizações no dashboard ao permitir um melhor controle em como as informações são apresentadas. A mudança de página não se relaciona com nenhum requisito funcional diretamente, porém, guia o design das visualizações ao permitir uma maior liberdade de posicionamento das informações.
    - **Feedback ao Usuário:**
        - **Visual:** Ao passar o mouse sobre o botão de mudança de página, ele muda de cor ou de tonalidade para indicar que é um elemento clicável. Após o clique, a transição para a nova página é imediata. O nome da página atual fica destacado no menu de navegação, servindo como um indicador claro de localização para o usuário dentro do dashboard.
