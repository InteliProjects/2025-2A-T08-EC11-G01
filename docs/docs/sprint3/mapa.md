---
sidebar_position: 4
title: Mapa no Dashboard
---
# Documentação de Teste – Página de Mapa no Dashboard (Power BI)

## Introdução 

&emsp;O objetivo da sprint 3 foi testar a página do dashboard que utiliza visualizações geográficas (mapas) para análise temporal e contextual de dados. A intenção foi avaliar a usabilidade do recurso, validar a transformação de dados aplicada e identificar pontos de melhoria no design e na interação.

&emsp;Inicialmente, foi explorado o uso de um tipo específico de mapa disponível apenas para ambientes dentro de uma organização. Por restrições de disponibilidade, essa opção não se mostrou adequada. Como nosso objetivo é abordar o dashboard para todos os usuários, inclusive aqueles que não possuem conta corporativa, optamos por substituir a visualização por outro tipo de mapa, de acesso mais amplo.

## Transformações de Dados

&emsp;Para garantir compatibilidade e consistência das visualizações, foi aplicada a seguinte transformação:

- Mescla de duas tabelas contendo dados de data e hora.
- Conversão da informação mesclada em formato DateTime.

&emsp;Essa transformação permitiu habilitar a análise temporal dos pontos no mapa, possibilitando a seleção de períodos específicos para exploração detalhada.

## Funcionalidades Testadas

- Mapa interativo com base temporal
    - Exibição de pontos georreferenciados em função do tempo.
    - Possibilidade de navegar por períodos específicos.

- Informações adicionais por ponto
    - Ao selecionar um ponto, são exibidos atributos contextuais (ex.: temperatura, umidade, etc.).

- Legenda lateral interativa
    - Exibição de legenda separada ao lado do mapa.
    - A legenda também funciona como filtro dinâmico dos pontos exibidos.

<div align="center">

![Análise Gestalt](../../static/img/sprint3/mapa.jpeg)

</div>


## Pontos de Melhoria

&emsp;O estilo visual do mapa ainda precisa de melhorias, pois as cores atuais não favorecem a análise clara dos dados, sendo necessário ajustar a paleta para facilitar a interpretação. Além disso, é importante avaliar opções de personalização que deixem a interação mais intuitiva para o usuário final. Também deve ser confirmada a acessibilidade, garantindo que o novo tipo de mapa escolhido funcione sem restrições de acesso para todos os usuários do dashboard.

## Conclusão

&emsp;O mapa mostra corretamente os pontos ao longo do tempo, atendendo ao objetivo de análise temporal. Os dados contextuais aparecem adequadamente ao selecionar pontos individuais e a legenda lateral está funcionando como filtro, permitindo refinar as análises. De forma geral, a página está funcional em termos de integração de dados, análise temporal e interação com filtros. Ainda assim, ajustes visuais e melhorias na paleta de cores são necessários para facilitar a interpretação das informações pelos usuários.