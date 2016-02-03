* Hash (assinatura digital) LAPIG/UFG download;
* Integração com as coleções de imagens do Earth Engine:
 * Landsat 8 (TOA)
 * Landsat 7 (TOA,SR)
 * Landsat 5 (TOA,SR)
 * MOD11A2;
 * MOD13Q1;
 * MOD09;
 * MCD45A1;
 * MCD12Q1;
 * SRTM (30m);
 * DMSP;
 * Hansen Global Forest;
 * TRMM;
* Apresentar o nome dos municípios a partir de uma determinada escala;
* Opção para mostrar apenas o contorno dos mapas;
* Ferramenta de inteligência territorial:
 * Parâmetros:
  * Coordenada
  * Raio de Análise
 * Saída:
  * Mapa de pastagens [Setor Censitário | Município];
  * Mapa de rebanho bovinho [Município];
  * Raio de análise;
  * Informações sumarizadas do raio de análise;
* Monitorar a quantidade de visualizações e download das camadas geográficas
* Divulgar o WMS do LAPIG-Maps
* Ferramentas de análise
 * Todas as ferramentas de análise devem ser desenvolvidas em regiões marginais da tela: bottom, right
 * Centralizar a criação e manipulação de coordenadas geográficas em um único componente, através de uma janela flutuante
 * Salvar coordenadas na sessão do usuário
 * Uma coordenada pode ser utilizada em qualquer ferramenta de análise: Series temporais, inteligência territorial, centralização na coordenada, pesquisa de camadas, relatório de informação nas proximidades da coordenada
 * Uma coordenada pode ser analisada em dimensões temporais e espaciais. Como tornar isso intuitivo para o usuário ? Como fundir esses dois tipos de análises e um resultado de fácil compreensão ?
 * O desafio está tornar essas análises acessíveis, facilitando a consulta e a interpretação dos dados.
* Ferramenta QGis:
 * Cálculo de área - script para automatizar cálculo e junção da informação com shape de município (e outros semelhantes);
* Séries temporais:
 * Composite Landsat
 * Upload de coordenadas geográficas
 * Média anual (Out-Abril)
 * Cálculo de regiões
* Ferramenta de compartilhamento de dados:
 * Pontos
 * Shapefiles
* Ferramenta de impressão:
 * Melhorar o tamanho e o formato da legenda para layers com muitas classes
 * Escala numerica ou de barra