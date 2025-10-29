---
sidebar_position: 2
title: Requisitos do Sistema
---

Este documento apresenta os requisitos funcionais e não funcionais do sistema de monitoramento de onças-pintadas por GPS-telemetria, utilizando tecnologias de edge computing. O sistema visa disponibilizar um mapa interativo para acompanhamento dos animais, permitir filtragens de dados e possibilitar a geração de relatórios a partir da base coletada.


### Requisitos Funcionais (RF)

* **RF01.** O sistema deve disponibilizar um mapa interativo para visualização da localização dos animais monitorados.
* **RF02.** O sistema deve apresentar o histórico de deslocamento de cada animal em diferentes períodos (horas, dias ou semanas).
* **RF03.** O sistema deve permitir a visualização de múltiplos animais simultaneamente no mapa.
* **RF04.** O sistema deve permitir a filtragem por animal específico (ID ou nome).
* **RF05.** O sistema deve permitir a filtragem por período de tempo (data e hora).
* **RF06.** O sistema deve permitir a geração de relatórios em formato CSV/Excel com dados de movimentação, eventos críticos e estatísticas.
* **RF07.** O sistema deve permitir a exportação de dados filtrados pelo usuário (por exemplo, apenas movimentação dos últimos 30 dias).
* **RF08.** O relatório deve incluir informações estatísticas como distância percorrida e áreas mais frequentadas.
* **RF09.** O sistema deve gerar alertas automáticos em caso de deslocamento anômalo, inatividade ou entrada em áreas de risco.
* **RF10.** O sistema deve permitir a consulta aos alertas no painel do usuário.
* **RF11.** O sistema deve registrar logs de acesso e de exportação de relatórios para controle de uso.

###  Requisitos Não Funcionais (RNF)

* **RNF01.** O sistema deve processar e exibir dados com atraso máximo de 30 segundos após recebimento de novos dados no banco de dados.
* **RNF02.** O sistema deve suportar no mínimo 500 registros de posição simultâneos sem perda significativa de desempenho.
* **RNF03.** A interface deve ser responsiva.
* **RNF04.** O mapa deve oferecer interação intuitiva, incluindo zoom e arrastar.
* **RNF05.** Os dados devem ser armazenados e transmitidos de forma criptografada.
* **RNF06.** O sistema deve possuir controle de permissões para restringir acesso a dados sensíveis.
* **RNF07.** O sistema deve operar com disponibilidade mínima de 90% durante o monitoramento.
* **RNF08.** Em caso de perda de conexão, o sistema deve realizar a sincronização automática dos dados assim que a rede for restabelecida.
* **RNF09.** O sistema precisa suportar escalabilidade conforme o crescimento do volume de dados.
