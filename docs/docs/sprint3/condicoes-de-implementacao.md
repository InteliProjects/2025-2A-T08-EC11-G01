---
sidebar_position: 2
title: Condições de implementação
---

## Condições de Implementação

### Definição de metas e análise do estado atual

**Estado Atual:** No estado atual, temos os dados, porém não especializados para a visualização e temos uma base da visualização, porém em um estado inicial. Além disso, não temos exportação web e não geramos relatório em PDF. Atualmente não temos uma conta PRO.

**Meta de para a entrega final:** Para a entrega final, teremos os dados especializados para a visualização, e a visualização dos dados em 3 formatos diferentes: gráficos, geração de relatórios (exportar relatório depende de uma conta PRO) e visualização de dados crus da tabela, temos exportação web (depende de uma conta PRO). As cores dos gráficos farão sentido em conjunto e dando destaque ao que é importante para o parceiro, o pdf gerado faz sentido para quem precisa de um relatório menor e mais generalista. Testes realizados para a usabilidade da plataforma.

**Passos para chegar na meta de implementação final:** 
- Licença Pro do Power BI: Para conseguir exportar Web e gerar os relatórios;
- Time especializado:
    - Engenheiro de dados -> Tratamento de dados e especialização dos dados para a visualização;
    - Especialista em PowerBI -> Importar os dados para o powerBI e criar e exportar a visualização;
    - Especialista em UX -> Fazer a verificação de uso de cores e gráficos utilizados, além de realizar testes de usabilidade e assegurar que a WCAG está sendo cumprida;


## RM-ODP

### Ponto de vista de Engenharia

<div align="center">

#### Wireframe de Monitoramento

![Wireframe de monitoramento](../../static/img/sprint3/wireframe1.png)

</div>

O wireframe de monitoramento é composto por uma área focada no mapa, que visa representar a movimentação de cada indivíduo. O mapa é interativo e apresenta filtros para refinar a pesquisa conforme a necessidade do usuário, além de permitir a escolha do tipo de visualização. Além disso, a legenda auxilia na identificação dos animais no mapa e informações mais dinâmicas que serão desenvolvidas posteriormente.

Existe outra área separada que traz informações climáticas do ambiente, que também podem ser filtradas por área. Por último, a área de alertas apresenta informações relevantes e pontos de atenção para o usuário que está acompanhando o processo, como a detecção de animais em áreas de risco, por exemplo.

Fluxo de funcionamento da dashboard 1 (exemplo): ao acessar, o usuário procura por onças (filtro de espécie) que por default retorna no mapa o trajeto de onças no dia. Ao analisar o mapa, deseja verificar melhor o comportamento de uma onça específica durante a semana, então utiliza os filtros “animal” e “período”. Posteriormente, verificar as condições climáticas do ambiente em que a onça pesquisada se concentra, utilizando o filtro “área”. Além disso, verifica os alertas para tomar ou não alguma providência de contenção.

**Fluxo:**

<div align="center">

![Fluxo de uso](../../static/img/sprint3/wireframe2.png)

</div>

<div align="center">

#### Wireframe Analítico

![Wireframe Analítico](../../static/img/sprint3/wireframe3.png)

</div>

No wireframe analítico, analisamos dados que possam trazer insights e servirem de base para tomar decisões informações que por default retornam valores do mês.
Existe uma área focada em dados demográficos, onde é possível verificar a quantidade de espécies em regiões de risco região. Além disso, é possível analisar também a distribuição geral de cada espécie por região. Já na outra área, é possível verificar informações climáticas, e os ponteiros (mínimos, médios e máximos) de cada componente. Essa informação também pode ser filtrada por área.
Fluxo de funcionamento da dashboard 2 (exemplo): o usuário visualiza o gráfico de espécies em ambientes de risco por região e, ao descansar o mouse identifica o valor inteiro de cada espécie. No gráfico de pizza, define a área que deseja analisar e a porcentagem de cada espécie em cada área. Em condições climáticas, identifica pela área de seja informações médias, mínimas e máximas de temperatura e umidade.


### Ponto de vista da Informação

**Dados necessários:** Localização, umidade e temperatura (com possibilidade de mapear precipitação).

**Já existentes e fornecidos:**
- Date
- Time
- Latitude
- Longitude
- Altitude

**Criados artificialmente:**
- Temperatura
- Umidade
- Região
- Espécie

Os dados já existentes foram fornecidos pela própria Sauá consultoria e tratados pelo grupo 3 (Amigos da Onça). Estes dados foram captados pelos sensores das próprias coleiras utilizadas na startup. 
Os demais dados não existiam pois não foram coletados previamente pelas coleiras. Estes foram gerados artificialmente utilizando uma função de geração de valores aleatórios do próprio Excel. Esse processo foi feito apenas para construção do protótipo inicial do dashboard no Power Bi, que necessitou de tais dados para construção de determinados gráficos e filtros. No MVP finalizado do projeto, tais dados não podem ser gerados artificialmente. Eles deverão ser captados pelas coleiras desenvolvidas pelo grupo 4 e chegar até o banco de dados usado pelo dashboard após tratamento de dados do grupo 2.

### Ponto de Vista de Negócios


O ponto de vista de Negócios, ou ponto de vista de Empresa, fala sobre a proposta, o escopo, os requisitos para o sistema, os participantes e seus papéis. Algumas políticas são extraídas do Termo de Abertura de Projeto do Inteli(TAPI). Nele, encontram-se:

**Escopo macro:** o projeto visa o desenvolver um sistema embarcado em coleiras de GPS-telemetria voltado ao monitoramento de fauna silvestre em ambientes remotos, com foco inicial no bioma Pantanal. A solução utilizará tecnologias de edge computing para realizar o processamento local dos dados coletados pelas coleiras, otimizando o envio apenas de informações relevantes via rede perimétrica de longo alcance(LoRa).

**Requisitos para o sistema:**
-Software embarcado que interprete e classifique os dados de localização e sensores;
- Algoritmo que identifique padrões ou comportamentos críticos;
- Módulo de transmissão para gateways locais via LoRa, e posterior envio para o servidor da Monitora Pantanal;
- Interface de testes e simulação de dados para validação em laboratório;
- Relatório técnico de arquitetura e desempenho da aplicação.

Além do TAPI, um meio para extrair aspectos do negócio foi o screening com a fundadora e CEO da Sauá, Carolina. Da conversa, foi possível definir usuários e alguns pontos-chave de desenvolvimento:

**Usuários principais:**
- Biólogos: enfrentam o desafio de transformar dados complexos de monitoramento em informações que realmente façam diferença para a preservação ambiental;
- Analistas de SI: dedicam seu conhecimento a criar soluções que conectem tecnologia e pesquisa de campo, garantindo que os biólogos possam se concentrar no que realmente importa.

**Pontos-chave de desenvolvimento:**
- Análise e visualização de dados: dashboards intuitivos, relatórios automatizados e exportáveis, que facilitem a interpretação, a tomada de decisão e a comunicação dos resultados;
- Suporte e confiabilidade: manutenção contínua, atualizações regulares e garantia de que a solução seja estável, segura e confiável em todas as etapas do uso;
- Integração com o fluxo de trabalho: compatibilidade com os métodos já utilizados pela equipe de pesquisa, garantindo que a adoção da solução seja natural, eficiente e sem atritos.

### Ponto de vista de Computação

Em relação ao escopo de computação, todo o dashboard da solução será construído com o Microsoft Power Bi, que é um produto de software para Business Intelligence. Um protótipo inicial do dashboard já foi desenvolvido, contemplando apenas a parte analítica deste.

<div align="center">

#### Protótipo Inicial

![Prototipo Inicial](../../static/img/sprint3/prototipo-inicial.png)

</div>

Para seu desenvolvimento, a equipe utilizou os dados já existentes e fornecidos pela Sauá sobre a movimentação de alguns animais. Tais dados, como mencionado no **ponto de vista de informação**, são os dados de Date, Time, Latitude, Longitude, Altitude. Além dessses, para gerar os gráficos e possibilitar determinados filtros do dashboard, também foram gerados dados de maneira artificial: temperatura, umidade, região, espécie. 

<div align="center">

#### Dados utilizados

![Wireframe Analítico](../../static/img/sprint3/Dados.png)

</div>

Por fim, a fonte de dados usada no arquivo de projeto (.pbix) deste dashboard se resumiu a uma única planilha do Excel contendo todas as colunas de dados mencionados. Portanto, a exibição de modelo na interface do Power BI Desktop apresenta uma única tabela (database_teste) com tais informações.

### Ponto de vista de Tecnologia

Atualmente, os dashboards desenvolvidos estão disponíveis apenas pelo aplicativo do Power BI, o que limita o acesso dos usuários e também impede a exportação dos relatórios. Para tornar esses materiais mais acessíveis e flexíveis, seria necessário contar com uma licença paga do Power BI. Com ela, seria possível disponibilizar os dashboards diretamente pela web, sem exigir que o usuário tenha o aplicativo instalado, além de habilitar a opção de exportação dos relatórios para diferentes formatos, facilitando o compartilhamento e o uso das informações em outros contextos.

