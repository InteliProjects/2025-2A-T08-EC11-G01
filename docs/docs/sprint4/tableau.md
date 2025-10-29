# Mudança para Tableau

Inicialmente, o projeto estava sendo desenvolvido no **Power BI**, mas a versão gratuita apresentava **muitas limitações**, principalmente na visualização de mapas e no uso de recursos interativos.

Por esse motivo, optamos por migrar para o **Tableau Public**, que, mesmo na versão gratuita, **oferece mais funcionalidades**, como visualização em mapa satelital, heatmaps, e interatividade mais fluida. Essa mudança também permitiu atender a um dos **requisitos solicitados no projeto**: exibir a visualização dos dados sobre um mapa real (imagem de satélite), o que era inviável no Power BI free.

---

## Página 1: Gráficos de Contagem e Deslocamento

Esta página apresenta três seções principais:

* **Gráfico 1 (Barras Empilhadas):** Mostra a contagem de cada espécie (Macaco, Onça e Tatu) por região (A-F). O uso das cores facilita a comparação entre as espécies e as diferenças regionais.
* **Gráfico 2 (Pizza):** Exibe a proporção geral de cada espécie no total de registros, permitindo uma visão rápida da distribuição populacional.
* **Gráfico de Linha (Deslocamento):** Mostra a variação do deslocamento das espécies ao longo do tempo, com base na data. Esse gráfico ajuda a identificar picos de atividade e padrões temporais.

Todos os gráficos possuem filtros de **Mês de Date** e **Região**, permitindo uma análise personalizada e interativa.

<div align="center">

![Análise Gestalt](../../static/img/sprint4/grafico.png)

</div>

---

## Página 2: Mapa de Calor (Heatmap)

Esta visualização apresenta um **mapa de calor** mostrando a concentração de registros de animais por localização geográfica. As áreas com maior densidade de ocorrências aparecem em **tons quentes (vermelho/amarelo)**, indicando maior atividade.

O filtro **Semana de Date** permite explorar a distribuição dos dados semana a semana, facilitando a identificação de mudanças de comportamento.

A **visualização satelital** foi um dos motivos principais para a migração ao Tableau, pois possibilita uma análise espacial mais realista e intuitiva.

<div align="center">

![Análise Gestalt](../../static/img/sprint4/mapa_heatmap.png)

</div>

---

## Página 3: Mapa de Pontos

Nesta página, cada ponto representa uma observação individual de animal. As cores dos pontos variam conforme a **velocidade (Speed)** registrada, indo de tons frios (baixa velocidade) a tons quentes (alta velocidade).

Assim como nas outras páginas, é possível filtrar por **semana** e visualizar histórico de movimentação.

O mapa usa **camada de satélite**, oferecendo contexto geográfico real sobre o ambiente de observação.

<div align="center">

![Análise Gestalt](../../static/img/sprint4/mapa_pontos.png)

</div>

---

## Página 4: Mapa de Rotas

Aqui, as **rotas de deslocamento** são traçadas entre os pontos de localização de cada animal. Cada linha representa um caminho percorrido, com a **cor variando conforme o valor de Course (direção)**.

O painel lateral permite selecionar faixas de curso e semanas específicas, tornando a análise mais detalhada.

O uso da visualização **em mapa real** novamente demonstra as vantagens da migração para o Tableau, que possibilitou reproduzir a movimentação dos animais de forma espacialmente precisa.

<div align="center">

![Análise Gestalt](../../static/img/sprint4/mapa_rotas.png)

</div>

---

## Conclusão

A migração para o Tableau trouxe **maior liberdade de visualização, interatividade e realismo**, permitindo explorar os dados de fauna de maneira muito mais rica.

Com o uso dos **mapas satelitais** e dos **filtros interativos**, foi possível cumprir o requisito de visualização espacial solicitada e aprimorar significativamente a experiência analítica do projeto.