### Geração do arquivo SLD

Inserida na preparação do dado pré-inserção, esta etapa agrega simbologia aos dados geográficos, por meio da legenda, no formato SLD.
 
* Utilizar o aplicativo Quantum GIS para gerar legenda neste formato. 

  * No caso de arquivo vetorial, gerar a legenda clicando com o botão direito sobre a camada - "Propriedades" - "Estilo". Definir a legenda e salvar em "Estilo" - "Salvar Estilo" - "Arquivo SLD". 

Obs.: Para séries temporais (como desmatamento ao longo dos anos, por exemplo) definir uma única legenda com base na camada com maior valor (graduado conforme tamanho da área desmatada, por exemplo) e aplicar a mesma para todos os anos, lembrando que a classe no atributo de cada camada deve ser exatamente a mesma.

  * Para dados raster (séries temporais) a ferramenta para geração de legenda no formato “SLD” encontra-se no menu “Complementos-Save Style As SLD”.