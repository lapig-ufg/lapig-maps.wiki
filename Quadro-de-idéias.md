* Hash (assinatura digital) LAPIG/UFG download;
* Integração com as coleções de imagens do **Earth Engine**:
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
* Limites dos estados, reforçar a cor/contorno pois fica quase imperceptível ao aplicar Zoom. Caso seja necessário até mesmo trocar a cor para vermelho por exemplo.
* Monitorar a quantidade de visualizações e download das camadas geográficas
* Divulgar o WMS do LAPIG-Maps
* **Ferramentas de análise**
 * Todas as ferramentas de análise devem ser desenvolvidas em regiões marginais da tela: bottom, right
 * Centralizar a criação e manipulação de coordenadas geográficas em um único componente, através de uma janela flutuante
 * Uma coordenada pode ser utilizada em qualquer ferramenta de análise: Series temporais, inteligência territorial, centralização na coordenada, pesquisa de camadas, relatório de informação nas proximidades da coordenada
 * Uma coordenada pode ser analisada em dimensões temporais e espaciais. Como tornar isso intuitivo para o usuário ? Como fundir esses dois tipos de análises e um resultado de fácil compreensão ?
 * O desafio está tornar essas análises acessíveis, facilitando a consulta e a interpretação dos dados.
* **Ferramenta QGis:**
 * Hagen's filter
 * Random Forest
 * MODIS VI Quality Filter
 * Plugin que envia dados direto para o Mapa Interativo: Após a finalização de uma camada, criar um botão para envio direto para o Mapa Interativo, sem necessidade de executar script. No caso seria um botão "Enviar para o Mapa Interativo", ao clicar nele abriria uma tela para cadastro da camada "Nome, Descrição, Fonte, Escala...", depois disso seria necessário uma senha. Essa camada ficaria disponível para pré visualização, sendo necessário autorizar a sua inserção lá no Portal.
* **Séries temporais:**
 * Composite Landsat
 * Upload de coordenadas geográficas
 * Cálculo de regiões
* **Ferramenta de impressão:**
 * Melhorar o tamanho e o formato da legenda para layers com muitas classes
 * Escala numerica ou de barra
* **Ferramenta de FeatureInfo:**
 * Consultar dados temporais para um coordenada ou região;
 * Como o uso da terra evoluiu em uma região ? Como o desmatamento evoluiu em um município ?
 * Ao abrir informações do Município, ter um botão para ir para a ferramenta de inteligência territorial, já com o Município selecionado/ pré-definido.
* **Sessão do usuário:**
 * Upload de coordenadas;
 * Upload de dados vetoriais (SHP e KML);
 * Compartilhar dados entre usuários;
* **Ferramenta de séries temporais:**
 * Análise de várias coordenadas/regiões e envio por email;
 * Mostrar o nome das coordenadas no mapa;
 * Possibilidade de trocar os ícones;
 * Personalização da série temporal (cor das linhas)
 * Quicklook da série temporal por data e área visualizada (Múltipla da resolução temporal)
 * Utilizar BFAST multiprocesso (pacote foreach)
 * Pontos duplicados entre as áreas de sobreposição de duas cenas Landsat;
 * Verificar possibilidade de uso do BFAST no landsat entre:
  * Aplicar BFAST depois de aplicar o hagen's filter, utilizando fmask(cloud mask) como pixel reliability
  * Verificar possibilidade de desconsiderar periodos faltando na série landsat para aplicação do BFAST
 * Adicionar ao gráfico da tendência o intervalo de confidência dos breakpoints
 * Possibilidade de mostrar os componentes sazonal e ruído
 * Possibilidade de auto identificar o período mínimo de mudança de uma série, utilizando os intervalos de confidência dos breakpoints
 * Criar o CSV com apenas os valores mostrados na tela para a aba de séries
 * Colocar um botão de ajuda no lado direito da ferramenta de séries temporais, com uma breve e direta informação do que são as Séries Temporais e Tendências(falar sobre o Bfast).
 * Compartilhamento de pontos/coordenadas interessantes, por e-mail ou login...
* **Internacionalização:**
 * Botão para trocar o idioma;
* **Ferramenta de Inteligência Territorial:**
 * Mapa por municípios, de todas as informações carregadas, para toda a região de interesse
 * Novos dados: Licenças ambientais e dados de mineradoras
 * Percentual do dado para toda a região
 * Gráfico do dado para todos os municípios
* **Ferramentas de listagem de camadas:**
 * Inserir documentos nas informações de camadas
 * Dicionário de dados
* **Ajuda:**
 * Criar vídeos tutorial de cada uma das ferramentas. 