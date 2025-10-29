# Evolução do Dashboard no Tableau

## Contexto da evolução

Durante o desenvolvimento do projeto, o dashboard passou por uma **evolução significativa**. O foco inicial era apenas exibir as ocorrências de animais em diferentes regiões, mas com o tempo o objetivo se ampliou para incluir **análises mais detalhadas e interativas**, além de uma **melhor experiência visual** para o usuário final.

---

## Fase 1: Primeiros gráficos e visualização básica

Na primeira versão, o painel continha apenas alguns **gráficos de barras, linhas e pizza**, mostrando a contagem de espécies por região, o deslocamento ao longo do tempo e a distribuição percentual entre espécies.

Embora funcional, essa etapa ainda não possuía filtros dinâmicos nem interação entre os elementos.

---

## Fase 2: Introdução de mapas e camadas satelitais

Com a migração para o Tableau, foi possível adicionar **mapas geográficos com visualização satelital**, um recurso solicitado no projeto para representar melhor as áreas monitoradas.

Essa versão trouxe três tipos de mapa:

* **Mapa de Pontos:** mostrando cada ocorrência de animal individualmente.
* **Mapa de Calor (Heatmap):** destacando as áreas com maior concentração de atividades.
* **Mapa de Rotas:** conectando os pontos para ilustrar os deslocamentos dos animais.

Essas camadas ajudaram a **visualizar os padrões de movimentação e concentração espacial** de forma muito mais realista e intuitiva.

---

## Fase 3: Implementação de filtros e interatividade

A versão mais recente trouxe **filtros dinâmicos** no topo do dashboard, permitindo ao usuário selecionar parâmetros como:

* **Gênero**
* **Área**
* **Data**
* **Espécie**

Esses filtros tornaram a análise muito mais **flexível e personalizável**, permitindo que diferentes combinações fossem exploradas em tempo real. Além disso, a navegação entre os modos de visualização (Gráficos, Heatmap, Caminhos) foi aprimorada por meio de **botões interativos coloridos**, tornando o uso mais fluido e amigável.

---

## Fase 4: Integração climática e contextualização

Na etapa final, o painel recebeu **dados climáticos complementares**, como:

* Temperatura mínima, média e máxima.
* Umidade mínima e média.
* Pluviosidade mínima e média.

Essas informações foram integradas em um **climograma**, permitindo correlacionar a ocorrência de animais com fatores ambientais.

Essa camada de contexto ampliou o escopo do dashboard, aproximando-o de uma ferramenta de **monitoramento ambiental completa**.

---

## Visualização de cada página

<div align="center">

![Análise Gestalt](../../static/img/sprint5/grafico.png)

</div>

<div align="center">

![Análise Gestalt](../../static/img/sprint5/mapa_heatmap.png)

</div>

<div align="center">

![Análise Gestalt](../../static/img/sprint5/mapa_rotas.png)

</div>

<div align="center">

![Análise Gestalt](../../static/img/sprint5/mapa_pontos.png)

</div>



## Publicação e acesso online

Após as melhorias, o dashboard foi **publicado no Tableau Public**, permitindo acesso direto pela web atravez do seguinte link: [Dashboard](https://public.tableau.com/app/profile/gabriel.coutinho/viz/Projeto_Jaguatat/PontosDash).

Isso significa que **apenas as pessoas com o link podem acessar livremente o dashboard**, sem necessidade de instalar software adicional, apenas acessando o link da visualização.

Essa publicação em modo web cumpre o objetivo de **acessibilidade e transparência** do projeto, tornando as informações abertas e facilmente exploráveis para as partes interessadas.

---

## Conclusão

A evolução do dashboard reflete o avanço técnico e analítico do projeto: de simples gráficos estáticos para uma **plataforma interativa, visualmente rica e acessível pela internet**.

O uso do Tableau permitiu integrar **visualização espacial, filtros inteligentes e dados ambientais**, entregando uma solução completa de monitoramento e análise de fauna que pode ser **acessada e explorada por qualquer usuário em tempo real**.
