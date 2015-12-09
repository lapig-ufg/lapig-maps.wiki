## Para gerar a informação de desmatamento com base nos dados do PMDBBS é necessário seguir os seguintes passos:

### Extração dos polígonos de desmatamento com base no dado de área antrópica

* Pegar o ano anterior e subtrair do ano subsequente utilizando a opção Vetor - Geoprocessamento - Diferença do Qgis.

### Cálculo da área desmatada 

Os polígonos que restam da diferença referem-se à área desmatada. Para calcular a área, segue-se os seguintes passos:

* Após esse processo, calcular a área em metros quadrados (ver Dados por área por município) e verificar a geometria dos polígonos, (validar conforme a área informada nos relatórios do PMDBBS, eliminando os polígonos com formas do tipo estrada e afins, com base no tamanho da área do polígono). 
* Para disponibilização no portal, a área deve estar em hectares. Para esse procedimento, atualizar a coluna área para Km² (divide por 1.000.000) e depois atualiza novamente dividindo por 0.01.
Exemplo: a área desmatada para o Cerrado entre 2008 e 2009 foi de 7748 km², equivalente à 774800 ha (1 km² equivale a 100 ha).