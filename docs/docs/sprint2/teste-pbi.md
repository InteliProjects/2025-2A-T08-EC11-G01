---
sidebar_position: 1
title: Desenvolvimento inicial de Dashboard no Power BI
---

# Desenvolvimento de Dashboard

Nesta fase inicial do projeto de desenvolvimento do dashboard, optou-se por testar o uso do Power BI como ferramenta de visualização de dados, em vez de desenvolver uma nova interface do zero. Essa escolha levou em consideração o fato de o parceiro não ser especialista em ferramentas de desenvolvimento web, o que poderia dificultar a manutenção do dashboard a longo prazo. Além disso, o Power BI oferece facilidade na manipulação dos dados, recursos visuais com boa estética e a possibilidade de criar novos gráficos de forma intuitiva, tornando o processo de evolução do dashboard mais simples e acessível.

O objetivo foi validar se o Power BI atenderia às necessidades de análise e visualização, permitindo uma compreensão clara das informações monitoradas.

## Teste Inicial de Dashboard

Para o teste inspirado em um wireframe, utilizamos as seguintes colunas de dados:

### Colunas já existentes (originais):
- **Date**
- **Time**
- **Latitude**
- **Longitude**
- **Altitude**

### Colunas criadas artificialmente para enriquecer a análise:
- **Temperatura**
- **Umidade**
- **Região**
- **Espécie**

Para utilizar dados como Temperatura, Umidade e Região, seria necessário obtê-los por meio de ferramentas adicionais às coleiras de rastreamento dos animais, como, por exemplo, sensores ambientais distribuídos na região em que eles se movimentam, garantindo assim uma coleta mais completa e contextualizada das informações. Esses dados ainda não estão disponíveis, mas o parceiro já demonstrou interesse em obtê-los futuramente, motivo pelo qual optamos por apresentá-los nesta fase inicial, de forma a facilitar sua implementação no dashboard quando estiverem acessíveis.

**Resultado:**  
Esse teste foi bem-sucedido, os gráficos foram gerados conforme o esperado e a visualização apresentou fácil interpretação dos dados.  

<div align="center">![Carolina Garcia](../../static/img/sprint2/dashboard_inicial.png)</div>

## Teste de Visualização de Movimentação (Mapa de Calor)

Outro teste realizado foi a criação de uma visualização de movimentação dos animais através de um mapa de calor.  

Para este caso, utilizamos os dados originais nas colunas:  
- **Date**
- **Time**
- **Latitude**
- **Longitude**
- **Altitude**

**Resultado:**  
A manipulação dos dados foi realizada no Pandas, e o resultado no Power BI foi bastante satisfatório, permitindo uma compreensão clara da movimentação espacial.  

<div align="center">![Carolina Garcia](../../static/img/sprint2/mapa.jpeg)</div>

## Conclusão

Os testes realizados mostraram que o Power BI é uma solução viável para o desenvolvimento do dashboard, uma vez que as visualizações apresentaram resultados consistentes com o esperado, a interpretação dos dados ocorreu de forma simples e intuitiva e, além disso, o uso de manipulação prévia em Python (Pandas) ampliou significativamente as possibilidades de exploração. Diante desses resultados, decidiu-se continuar o desenvolvimento do projeto de dashboard utilizando o Power BI como ferramenta principal de visualização.
