![](https://raw.githubusercontent.com/lapig-ufg/lapig-maps/master/proj/tools/time-series/canvas-1.jpg)

### Dados:
* [Lista de camadas](https://github.com/lapig-ufg/lapig-maps/raw/master/proj/tools/time-series/earth-engine-layers.ods)
* Metadados:
 * Descrição
 * Satélite
 * Escala
 * Período
 * Unidade de medida
 * Fonte

### Interpolação:
* Algoritmos:
 * Savitzyky-Golay
 * [Hagens's Filter](http://www.appliedgeosolutions.com/?page_id=91)
* Mostrar informações sobre os algoritmos

### Estatísticas Básicas
* Min, Max, Mediana
* Média, Variância, Desvio Padrão

### Consultas:
* Geometrias:
 * Coordenadas
 * Coordenadas de uma propriedade
 * Polígono desenhado pelo usuário
 * Polígono existente em outras camadas da base de dados (GetFeatureInfo)
* Histórico de consultas

### Cadastro de pontos
![](https://github.com/lapig-ufg/lapig-maps/blob/master/proj/tools/print/canvas5.JPG)

* Opção de raio de análise
 * Realiza média dos valores dentro do raio.
* Mapa para pré-visualização e seleção de pontos.

### Tendências
![](https://github.com/lapig-ufg/lapig-maps/blob/master/proj/tools/print/canvas6.JPG)

* Visão de tendências para a ferramenta de séries temporais.
 * Permite analisar a tendência intrínseca à série temporal.

* Algoritmo: [BFAST](https://cran.r-project.org/web/packages/bfast/index.html)

* Ajuste de período de análise
* Permite uso de filtros:
 * Savitzky-Golay
 * [Hagens's Filter](http://www.appliedgeosolutions.com/?page_id=91)
* Operações básicas:
 * Ano (média)
 * Mês-ano (média)

### Novas Funcionalidades
![](https://raw.githubusercontent.com/lapig-ufg/lapig-maps/master/proj/tools/time-series/new-features.jpg)