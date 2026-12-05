# MultiENADE: o que explica o desempenho de cursos de Computação no ENADE 2021 além da divisão entre públicas e privadas

## RESUMO

O desempenho de cursos no Exame Nacional de Desempenho dos Estudantes (ENADE) costuma ser comparado pela divisão entre instituições públicas e privadas. Este trabalho apresenta o MultiENADE, componente do ecossistema EnadeX desenvolvido segundo a Design Science Research, e o utiliza para verificar, com três técnicas sobre a mesma base, se essa divisão se reproduz e o que existe além dela. Foram analisados 161 cursos de Ciência da Computação e Sistemas de Informação das regiões Norte e Nordeste no ENADE 2021, com a nota centrada pela média nacional de cada área e critérios de verificação fixados antes da execução. O agrupamento K-Means formou três perfis que reproduzem a divisão entre públicas e privadas (índice de Rand ajustado de 0,855), mas apenas pela pergunta sobre financiamento das mensalidades. Na regressão Random Forest, avaliada por validação cruzada repetida, a categoria administrativa sozinha explicou 6% da variação da nota, e o modelo com 14 variáveis, 49% (± 14%), incluindo 59% da variação entre os cursos públicos e 26% entre os privados. As variáveis de maior peso foram a bolsa de iniciação científica e um índice de trabalho e renda dos estudantes. As regras de associação mostraram vínculo fraco entre a percepção dos estudantes e o desempenho. Conclui-se que a divisão entre públicas e privadas é real, mas estreita, e que a análise multidimensional revela diferenças dentro de cada setor que uma comparação isolada não mostra.

**Palavras-chave:** ENADE; Mineração de dados educacionais; Análise multidimensional; Instituições públicas e privadas; Random Forest.

---

# 1 INTRODUÇÃO

Os microdados do Exame Nacional de Desempenho dos Estudantes (ENADE) permitem investigar as condições acadêmicas, socioeconômicas e institucionais do ensino superior brasileiro. Publicados pelo Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (INEP), eles reúnem informações sobre estudantes, cursos, instituições, condições de ingresso, aspectos socioeconômicos e percepções relacionadas à formação acadêmica. Apesar dessa riqueza, a exploração desses dados ainda ocorre com frequência de forma fragmentada, com análises concentradas em relações isoladas entre poucas variáveis.

A revisão apresentada por Lima et al. (2019) evidencia a recorrência de abordagens descritivas e de análises direcionadas a relações específicas entre variáveis do ENADE e de outros exames educacionais. No campo da Mineração de Dados Educacionais, diferentes técnicas já foram aplicadas aos dados do ENADE, como árvores de decisão, seleção de atributos, regressão linear e aprendizado de máquina automatizado (ARAÚJO, 2020; CRISPIM NETO, 2021; GUILHEN, 2024; VIANA FILHO; CARVALHO, 2025). Em geral, cada técnica é aplicada a uma pergunta própria; o uso de técnicas diferentes sobre a mesma base, de modo que uma possa verificar o que a outra encontrou, permanece menos explorado (seção 2.11).

Um dos padrões mais conhecidos nos resultados do ENADE é a diferença de desempenho entre cursos de instituições públicas e privadas (REZENDE et al., 2022; VIANA FILHO; CARVALHO, 2025). Essa diferença, porém, se sobrepõe a outras. A forma de financiamento das mensalidades distingue quase perfeitamente os dois setores (REZENDE et al., 2022), o turno do curso também se associa ao desempenho (ROSA et al., 2021), e a literatura relaciona o acesso às instituições públicas à condição socioeconômica dos estudantes (REZENDE et al., 2022). Uma comparação direta entre públicas e privadas não distingue o que é efeito da categoria do que é efeito desses outros fatores, nem mostra o que diferencia os cursos dentro de cada setor.

Nesse contexto, surge o problema de pesquisa deste trabalho: **os padrões encontrados por agrupamento, regressão e regras de associação nos microdados do ENADE convergem para a divisão entre instituições públicas e privadas? E o que eles mostram além dela?**

Separar o que a categoria administrativa resume do que diferencia os cursos dentro de cada setor tem consequências para quem usa os resultados do exame. Para a regulação, no âmbito do Sistema Nacional de Avaliação da Educação Superior (SINAES) e do INEP, indica até que ponto a categoria administrativa, isoladamente, descreve o desempenho dos cursos. Para coordenadores de curso e gestores institucionais, desloca a atenção do setor a que o curso pertence para fatores sobre os quais a instituição pode agir, como a oferta de iniciação científica e de bolsas acadêmicas. Para as políticas de financiamento estudantil, como o Fundo de Financiamento Estudantil (FIES) e o Programa Universidade para Todos (ProUni), mostra se a forma de custeio das mensalidades distingue perfis de cursos. Em todos os casos, os resultados descrevem associações e capacidade preditiva, e não efeitos causais.

O MultiENADE foi desenvolvido como artefato para responder a esse problema e integra as três técnicas em um mesmo processo de preparação, modelagem e interpretação dos dados. O objetivo geral deste trabalho é desenvolver e aplicar um processo computacional de análise multidimensional dos microdados do ENADE para verificar se agrupamento, regressão e regras de associação convergem para a divisão entre instituições públicas e privadas e o que revelam além dela.

Os objetivos específicos são:

- (a) desenvolver um processo de preparação e integração dos dados;
- (b) identificar perfis de cursos por meio de agrupamento;
- (c) investigar, por meio de regressão, os fatores associados ao desempenho médio dos cursos;
- (d) verificar, por meio de regras de associação, se as percepções dos estudantes sobre o curso se associam ao desempenho;
- (e) avaliar a consistência entre as três abordagens, comparando-as com a análise tradicional por tipo de instituição.

O MultiENADE é um dos componentes do EnadeX, um ecossistema de análise dos microdados do ENADE. Cabe a ele a análise multidimensional; outros componentes tratam da explicabilidade estatística, da segmentação visual e da análise temporal.

A pesquisa caracteriza-se como aplicada e quantitativa e foi conduzida segundo a Design Science Research, em duas fases: uma exploratória, de construção do artefato, e uma de verificação, com critérios fixados antes da execução das análises (seção 3.1). As três técnicas foram apoiadas por análise de componentes principais (PCA), valores SHAP e validação cruzada repetida. O estudo foi delimitado ao ENADE 2021 e aos grupos de cursos 4004 (Ciência da Computação, bacharelado) e 4006 (Sistemas de Informação) das regiões Norte e Nordeste.

O recorte segue o ambiente de aplicação do artefato, como propõe a Design Science Research (HEVNER et al., 2004; HEVNER, 2007): o projeto EnadeX foi desenvolvido no curso de Ciência da Computação do Centro Universitário Luterano de Palmas (TO), e o Nordeste foi incluído porque a região Norte, sozinha, não tinha cursos suficientes para os modelos (seção 3.3). Essa delimitação torna os resultados diretamente úteis para cursos e gestores da região, mas limita a sua generalização para outras regiões e áreas (seção 5).

A principal contribuição deste trabalho é mostrar como técnicas diferentes, aplicadas à mesma base, podem ser usadas para verificar e qualificar um achado já conhecido, e não apenas para descrevê-lo. Quando técnicas com pressupostos diferentes apontam para o mesmo resultado, a confiança nele aumenta (triangulação, seção 2.2); aqui, o agrupamento, a regressão e as regras de associação são confrontados entre si e com a comparação tradicional entre públicas e privadas, com critérios fixados antes da execução. A segunda contribuição é o próprio artefato, que torna o processo reproduzível e integra seus resultados ao ecossistema EnadeX. A terceira é a documentação da fase exploratória e da sua verificação, que mostra como as escolhas feitas na construção do artefato alteram os números apresentados.

O artigo está organizado da seguinte forma. A seção 2 apresenta o referencial teórico e os trabalhos relacionados. A seção 3 descreve o delineamento da pesquisa, a arquitetura do MultiENADE, os dados, a construção dos três modelos, o procedimento de verificação entre eles, a avaliação do artefato e as ameaças à validade. A seção 4 apresenta o artefato em uso e, em seguida, os resultados na ordem do argumento: a diferença entre os setores na amostra, o agrupamento, a regressão e a associação, seguidos de uma síntese. A seção 5 traz as considerações finais.

---

# 2 REFERENCIAL TEÓRICO

## 2.1 O ENADE e seus microdados

O ENADE integra o SINAES, instituído pela Lei nº 10.861/2004 com o objetivo de assegurar um processo nacional de avaliação das instituições de educação superior, dos cursos de graduação e do desempenho acadêmico de seus estudantes (BRASIL, 2004, art. 1º). Pela mesma lei, a avaliação do desempenho dos estudantes é feita por meio do ENADE, que é componente curricular obrigatório dos cursos de graduação, e é vedada a identificação nominal do resultado individual do estudante (BRASIL, 2004, art. 5º). O exame afere o desempenho dos estudantes em relação aos conteúdos previstos nas diretrizes curriculares da área, às habilidades para acompanhar a evolução do conhecimento e às competências para compreender temas exteriores ao âmbito específico da profissão (INEP, 2022b).

O exame é aplicado periodicamente às diferentes áreas do conhecimento, que são avaliadas em ciclos (INEP, 2022b). Desde 2010, é censitário para os estudantes habilitados e, desde 2011, apenas os concluintes fazem a prova (INEP, 2022a). Na edição de 2021, os cursos de Computação foram avaliados no Ano II do ciclo avaliativo (VIANA FILHO; CARVALHO, 2025).

A prova tem duas partes: a Formação Geral, comum a todas as áreas, com dez questões, e o Componente Específico da área, com 30 questões. A nota geral do estudante é a média ponderada das duas partes, com peso de 25% para a Formação Geral e de 75% para o Componente Específico (INEP, 2022b). Como o Componente Específico difere entre as áreas, notas de áreas diferentes não estão na mesma escala, ponto retomado na seção 3.4.

O exame é complementado pelo Questionário do Estudante, com 68 questões preenchidas on-line pelo estudante (INEP, 2022b). O questionário reúne informações socioeconômicas, como renda familiar, escolaridade dos pais, situação de trabalho e formas de financiamento do curso, e a percepção do estudante sobre o processo formativo. Os itens de percepção usam uma escala de concordância de 1 ("discordo totalmente") a 6 ("concordo totalmente"), com duas opções adicionais, "não sei responder" e "não se aplica" (INEP, 2022a). Na edição de 2021, o questionário incluiu ainda 11 questões sobre as consequências da pandemia de Covid-19 no processo formativo (INEP, 2022a).

O INEP divulga os resultados e as respostas no nível do estudante como microdados públicos. Para atender à Lei Geral de Proteção de Dados Pessoais (BRASIL, 2018) sem deixar de cumprir o caráter público da avaliação, os microdados são separados em vários arquivos, cada um com um grupo de variáveis e ordenado por variáveis distintas, o que dificulta a reidentificação dos estudantes. Os arquivos podem ser combinados pelo código do curso (`CO_CURSO`), mas não no nível do estudante: mesmo depois de ordenados pelo código do curso, a primeira linha de um arquivo não se refere ao mesmo estudante da primeira linha de outro. Além disso, são excluídos os resultados de cursos com apenas um estudante com resultado válido (INEP, 2022a). Essa estrutura define o nível em que as análises podem ser feitas, como se discute na seção 2.8.

## 2.2 Mineração de Dados Educacionais

A descoberta de conhecimento em bases de dados (KDD) é o processo não trivial de identificar, nos dados, padrões válidos, novos, potencialmente úteis e compreensíveis. A mineração de dados é uma das etapas desse processo, precedida pela seleção, pelo pré-processamento e pela transformação dos dados e seguida pela interpretação e avaliação dos padrões encontrados (FAYYAD; PIATETSKY-SHAPIRO; SMYTH, 1996). Essa sequência ajuda a ver que boa parte do trabalho, e das decisões que afetam o resultado, está antes e depois da aplicação dos algoritmos.

A Mineração de Dados Educacionais aplica esses métodos a dados educacionais para descobrir padrões, relações e informações úteis. Baker, Isotani e Carvalho (2011) destacam diferentes categorias de problemas nesse campo, incluindo predição, agrupamento, mineração de relações e descoberta de modelos. Entre as possibilidades destacadas pelos autores estão a classificação e a regressão para predição, o agrupamento para identificação de grupos, a mineração de relações para descoberta de associações e a descoberta de modelos para produção de conhecimento interpretável.

Aplicar mais de uma técnica ao mesmo problema também permite verificar um achado: quando métodos com pressupostos diferentes apontam para o mesmo resultado, a confiança nele aumenta; quando divergem, a divergência indica onde o resultado precisa ser qualificado. Essa ideia, conhecida como triangulação (JICK, 1979), é a base do procedimento de verificação deste trabalho (seção 3.8).

## 2.3 Regressão: modelo linear e Random Forest

Modelos supervisionados estimam uma variável de interesse a partir de outras características observadas. Neste trabalho, a variável-alvo é a nota média do curso, ajustada pela média nacional da sua área (seção 3.4).

A regressão linear múltipla supõe que a variável-alvo é uma combinação linear das variáveis explicativas mais um erro, e estima os coeficientes pelo método dos mínimos quadrados, que minimiza a soma dos quadrados das diferenças entre os valores observados e os previstos (JAMES et al., 2013, p. 61-62). A interpretação dos seus resultados depende de pressupostos: relação linear entre as variáveis e a resposta, erros não correlacionados e de variância constante, ausência de observações atípicas ou de alta alavancagem e baixa colinearidade entre as variáveis explicativas (JAMES et al., 2013, p. 92). Quando cada valor da variável-alvo é a média de \(n_i\) observações, a variância do erro é proporcional a \(1/n_i\), e uma solução é ajustar o modelo por mínimos quadrados ponderados, com pesos proporcionais a \(n_i\) (JAMES et al., 2013, p. 96). É o caso das notas médias de cursos com números diferentes de estudantes. Por ser simples e interpretável, a regressão linear também serve como modelo de comparação: indica quanto do desempenho de um modelo mais flexível vem do algoritmo e quanto vem das variáveis.

O método Random Forest combina múltiplas árvores de decisão, o que permite representar relações não lineares e interações entre características (BREIMAN, 2001). Cada árvore é treinada em uma amostra com reposição dos dados, e a média das previsões das árvores é mais estável do que a previsão de uma árvore isolada. Na formulação original, cada divisão pode usar apenas um subconjunto sorteado das variáveis, o que torna as árvores menos parecidas entre si (JAMES et al., 2013, p. 319); o tamanho desse subconjunto é um parâmetro do modelo e, quando igual ao total de variáveis, todas são consideradas em cada divisão. Parâmetros como o número de árvores, a profundidade máxima e o número mínimo de observações para dividir um nó ou formar uma folha controlam a complexidade do modelo. Essa flexibilidade é relevante em dados educacionais, nos quais as relações entre condições socioeconômicas, características institucionais e desempenho podem não ser lineares.

Como o objetivo deste trabalho é também interpretar os fatores associados ao desempenho, e não apenas prever a nota, os modelos são acompanhados de técnicas de explicação (seção 2.6), e a distinção entre predição e causalidade é tratada na seção 2.8.

## 2.4 Agrupamento e redução de dimensionalidade

A análise de agrupamentos busca identificar conjuntos de observações com características semelhantes sem utilizar uma variável-alvo previamente definida. O K-Means é um dos métodos mais utilizados nessa finalidade e procura particionar as observações em \(k\) grupos minimizando a distância entre os elementos e o centro de seus respectivos grupos (MACQUEEN, 1967). Como o resultado depende dos centros iniciais, o algoritmo costuma ser executado várias vezes a partir de inícios diferentes, mantendo-se a solução de menor soma das distâncias aos centros.

Por se basear em distâncias, o K-Means é sensível à escala das variáveis: uma variável com valores maiores dominaria a formação dos grupos. Por isso, é comum padronizar as variáveis antes do agrupamento (JAMES et al., 2013, p. 399). Na padronização pelo escore z, de cada valor subtrai-se a média da variável e divide-se o resultado pelo seu desvio-padrão, de modo que todas passam a ter média 0 e desvio-padrão 1.

A qualidade de uma partição pode ser avaliada pelo coeficiente de silhouette, que compara a proximidade de cada observação ao próprio grupo com a proximidade ao grupo vizinho e varia de −1 a 1 (ROUSSEEUW, 1987). Para comparar duas partições, como a produzida pelo algoritmo e uma classificação conhecida, utiliza-se o índice de Rand ajustado (ARI), que vale 1 quando as partições coincidem e fica próximo de 0 quando a coincidência é a esperada ao acaso (HUBERT; ARABIE, 1985). O mesmo índice permite medir a estabilidade do agrupamento, comparando as partições obtidas com sementes aleatórias diferentes.

A Análise de Componentes Principais (PCA) representa um conjunto de variáveis por um número menor de componentes. O primeiro componente é a combinação linear das variáveis, padronizadas, com a maior variância possível; os seguintes, não correlacionados com os anteriores, capturam a variância restante (JAMES et al., 2013, p. 375). A proporção da variância explicada por cada componente indica quanto da informação original ele preserva (JAMES et al., 2013, p. 382). A PCA serve tanto para visualizar dados multidimensionais em duas dimensões quanto para condensar variáveis correlacionadas que medem um mesmo construto antes da modelagem (JOLLIFFE; CADIMA, 2016).

## 2.5 Regras de associação

As regras de associação identificam padrões de coocorrência entre características de um conjunto de observações, chamadas de transações. Uma regra \(A \rightarrow C\) indica que as transações que contêm o conjunto de itens \(A\) (antecedente) tendem a conter também o conjunto \(C\) (consequente). O algoritmo Apriori é tradicionalmente empregado para descobrir os conjuntos frequentes de itens e construir regras a partir deles (AGRAWAL; SRIKANT, 1994). Ele parte da propriedade de que todo subconjunto de um conjunto frequente também é frequente, o que permite descartar cedo as combinações que não atingem a frequência mínima.

As regras são avaliadas por três medidas. O suporte é a proporção das \(N\) transações que contêm todos os itens da regra; a confiança é a proporção das transações com o antecedente que contêm também o consequente (AGRAWAL; SRIKANT, 1994); e o lift compara a confiança com a frequência do consequente na base inteira (BRIN et al., 1997):

\[ \text{suporte}(A \rightarrow C) = \frac{n(A \cup C)}{N} \qquad \text{confiança}(A \rightarrow C) = \frac{\text{suporte}(A \rightarrow C)}{\text{suporte}(A)} \qquad \text{lift}(A \rightarrow C) = \frac{\text{confiança}(A \rightarrow C)}{\text{suporte}(C)} \]

em que \(n(A \cup C)\) é o número de transações que contêm os itens de \(A\) e de \(C\). Um lift igual a 1 indica que antecedente e consequente ocorrem juntos com a frequência esperada se fossem independentes; valores acima de 1 indicam que ocorrem juntos com mais frequência do que isso, e valores abaixo de 1, com menos.

Os limiares de suporte e confiança são escolhidos pelo analista e determinam quais regras aparecem. Como o número de regras cresce rapidamente com o número de itens, e muitas delas repetem a mesma relação com os itens em outra ordem, é comum limitar o tamanho das regras e ordenar o resultado por uma das medidas. As regras descrevem coocorrências, e não relações de causa e efeito.

## 2.6 Explicabilidade e seus limites

Em modelos como o Random Forest, a relação entre as variáveis e a previsão não pode ser lida diretamente nos parâmetros, como nos coeficientes de uma regressão linear. Técnicas de explicabilidade permitem examinar a contribuição das variáveis para as previsões produzidas por esses modelos.

Os valores SHAP (LUNDBERG; LEE, 2017), baseados nos valores de Shapley da teoria dos jogos cooperativos, decompõem cada previsão em contribuições aditivas de cada variável, na mesma unidade da variável-alvo: a previsão é igual a um valor de base, a média das previsões, somado às contribuições de todas as variáveis. Isso permite saber não só quais variáveis pesam mais, mas em que direção atuam e com que tamanho de efeito.

Os valores SHAP têm, porém, limites que condicionam a sua leitura. Primeiro, eles explicam o modelo, e não o fenômeno: indicam como cada variável contribuiu para a previsão, o que não equivale a dizer que alterar a variável alteraria o desempenho. Segundo, quando as variáveis são correlacionadas, a contribuição pode ser repartida entre elas de forma pouco intuitiva, e métodos que supõem independência entre as variáveis podem produzir explicações muito diferentes do comportamento real do modelo (AAS; JULLUM; LØLAND, 2021). Terceiro, as contribuições descrevem o modelo nos dados em que são calculadas: quando calculadas nos próprios dados de treino, incluem também o que o modelo ajustou a esses dados. Por esses motivos, os valores SHAP são lidos neste trabalho como descrição do modelo, por blocos de variáveis correlacionadas e em previsões feitas fora do treino (seção 3.8).

## 2.7 Avaliação de modelos

O desempenho de um modelo deve ser medido em dados que não participaram do seu ajuste: o erro calculado nos próprios dados de treino tende a ser menor do que o erro em dados novos, sobretudo em modelos flexíveis (JAMES et al., 2013, p. 30-32). A forma mais simples é separar uma parte das observações para teste. Essa estimativa, porém, pode variar muito conforme as observações sorteadas para cada parte (JAMES et al., 2013, p. 178). Na validação cruzada com \(k\) partes (*k-fold*), as observações são divididas aleatoriamente em \(k\) grupos de tamanho semelhante; cada grupo é usado uma vez para avaliação, com o modelo ajustado nos demais, e a estimativa final é a média das \(k\) avaliações (JAMES et al., 2013, p. 181). Repetir a validação cruzada com embaralhamentos diferentes permite observar também a dispersão da estimativa, o que é útil em amostras pequenas.

Neste trabalho, o desempenho é medido pelo coeficiente de determinação (\(R^2\)) e pelo erro absoluto médio (MAE):

\[ R^2 = 1 - \frac{\sum_i (y_i - \hat{y}_i)^2}{\sum_i (y_i - \bar{y})^2} \qquad \text{MAE} = \frac{1}{n}\sum_i \lvert y_i - \hat{y}_i \rvert \]

em que \(y_i\) é o valor observado, \(\hat{y}_i\) o valor previsto e \(\bar{y}\) a média. O \(R^2\) é a proporção da variância da variável-alvo explicada pelo modelo (JAMES et al., 2013, p. 70). Nos dados de treino de um modelo linear, ele fica entre 0 e 1; em dados de avaliação, pode ser negativo, quando o modelo prevê pior do que a média. O MAE é medido na unidade da variável-alvo, neste caso em pontos da nota. Para saber se um modelo acrescenta algo, compara-se o seu desempenho com o de modelos mais simples avaliados nas mesmas divisões dos dados.

A raiz do erro quadrático médio (RMSE), também usada, é a raiz quadrada da média dos quadrados dos erros; por elevar os erros ao quadrado, pesa mais os erros grandes do que o MAE. O \(R^2\) pode ainda ser calculado dentro de subgrupos das observações: nesse caso, a variância de referência é a das observações em torno da média do próprio subgrupo, e o \(R^2\) mede quanto da variação dentro dele o modelo explica.

Para medir a associação entre duas variáveis sem supor uma relação linear, usa-se a correlação de postos de Spearman (1904), que calcula a correlação sobre a ordem dos valores, e não sobre os próprios valores. Ela varia de −1 a 1 e capta relações monotônicas, nas quais uma variável tende a crescer ou a diminuir quando a outra cresce.

Um cuidado necessário é evitar o vazamento de dados (*data leakage*), definido como a introdução, no processo de modelagem, de informação sobre o alvo que não estaria legitimamente disponível (KAUFMAN et al., 2012). Na validação cruzada, ele ocorre quando uma etapa ajustada aos dados, como a padronização, a PCA ou a seleção de variáveis, é feita com todas as observações antes da divisão: os dados de avaliação passam a influenciar o modelo, e o desempenho medido fica otimista. A forma de evitar é ajustar todas essas etapas apenas com os dados de treino de cada divisão.

Por fim, há um limite para o desempenho alcançável. A nota média de um curso é uma estimativa feita com os seus estudantes e, como toda média de \(n\) observações, tem variância de amostragem proporcional a \(1/n\) (JAMES et al., 2013, p. 96). Em cursos com poucos estudantes, parte da diferença entre as médias é ruído de amostragem, que nenhuma variável do curso pode prever. A ideia de que erros de medida limitam a associação que se pode observar entre duas grandezas remonta à correção por atenuação de Spearman (1904). Assim, a parte da variância do alvo que não é ruído funciona como teto para o \(R^2\) (seção 3.6).

## 2.8 Cuidados na interpretação: causalidade, nível de análise e respostas de percepção

Um modelo pode ser construído para prever a variável-alvo ou para compreender como ela se relaciona com as variáveis explicativas. Na predição, o modelo pode ser tratado como uma caixa-preta, desde que preveja bem; na inferência, interessa a forma da relação (JAMES et al., 2013, p. 17-19). Em nenhum dos casos, com dados observacionais, uma associação estabelece causalidade: uma variável pode prever bem a nota por ser consequência do desempenho, ou por estar associada a outro fator não observado.

Outro cuidado diz respeito ao nível de análise. Robinson (1950) mostrou que a correlação calculada com dados agregados, chamada de correlação ecológica, em geral não é igual à correlação entre as mesmas características nos indivíduos e não pode substituí-la. No exemplo do autor, com dados dos Estados Unidos de 1930, a correlação entre cor da pele e analfabetismo era de 0,203 entre os indivíduos e de 0,946 quando calculada com os dados agregados por região. Atribuir aos indivíduos uma relação observada em agregados é conhecido como falácia ecológica. Como os microdados do ENADE não permitem vincular os arquivos no nível do estudante (seção 2.1), as conclusões deste trabalho sobre variáveis de arquivos diferentes valem para cursos, e não para estudantes.

Os itens de percepção do questionário também exigem cautela. Thorndike (1920) observou que avaliadores, ao julgar várias qualidades de uma mesma pessoa, produziam notas muito correlacionadas entre si, influenciados por uma impressão geral, o que chamou de efeito halo. Em questionários de percepção, efeito semelhante faz com que o estudante que avalia bem o curso tenda a avaliar bem cada um dos seus aspectos. Krosnick (1991) descreve ainda o *satisficing*: quando responder de forma ótima exige muito esforço, parte dos respondentes dá apenas uma resposta satisfatória, o que inclui deixar de diferenciar os itens de uma bateria de avaliações. Uma das formas dessa não diferenciação é dar a mesma resposta a todos os itens (em inglês, *straight-lining*). Nos dois casos, a resposta a cada item passa a refletir menos o aspecto avaliado e mais uma avaliação geral.

## 2.9 Design Science Research

O desenvolvimento do MultiENADE foi orientado pela Design Science Research (DSR), abordagem voltada à construção e avaliação de artefatos que resolvem problemas relevantes. Hevner et al. (2004, p. 77) classificam os artefatos em constructos, que são o vocabulário e os símbolos do problema; modelos, que são abstrações e representações; métodos, que são algoritmos e práticas; e instanciações, que são sistemas implementados. Os autores propõem sete diretrizes para a pesquisa: o artefato como resultado; a relevância do problema; a avaliação do artefato; as contribuições da pesquisa; o rigor dos métodos; o projeto como processo de busca; e a comunicação dos resultados (HEVNER et al., 2004, p. 83).

A avaliação ocupa lugar central nessa abordagem. Hevner et al. (2004, p. 85-86) propõem critérios de qualidade do artefato, como funcionalidade, consistência, acurácia, confiabilidade e usabilidade, e cinco tipos de métodos de avaliação: observacionais, analíticos, experimentais, de teste e descritivos.

Peffers et al. (2007, p. 52-56) organizam a pesquisa em seis atividades: identificação do problema e motivação; definição dos objetivos da solução; projeto e desenvolvimento; demonstração; avaliação; e comunicação. Hevner (2007, p. 88) acrescenta que a pesquisa começa em um ambiente de aplicação concreto, que fornece os requisitos e os critérios de aceitação do artefato, e que o artefato deve voltar a esse ambiente para ser testado em campo. A seção 3.1 descreve como esses elementos foram aplicados neste trabalho.

## 2.10 Diferenças entre instituições públicas e privadas

A diferença de desempenho entre cursos de instituições públicas e privadas é um dos padrões mais recorrentes nos resultados do ENADE. Bervian e Corrêa (2015), ao analisarem os conceitos do ENADE 2012 dos cursos de Administração de Santa Catarina, encontraram desempenho significativamente maior nas instituições públicas, enquanto a organização acadêmica (universidade, centro universitário ou faculdade) não apresentou diferença significativa. No ENADE 2017, a nota média dos estudantes de instituições públicas foi de 46,8 pontos, contra 41,9 nas privadas, considerando todos os cursos, e de 47,9 contra 43,6 em Sistemas de Informação (REZENDE et al., 2022, p. 166). Nos cursos de Computação do ENADE 2021, a categoria administrativa teve efeito significativo sobre a nota dos cursos, com as públicas federais à frente, seguidas das estaduais (VIANA FILHO; CARVALHO, 2025).

<!-- PENDENTE (D14): conferir BERVIAN; CORRÊA (2015) no original (https://periodicos.ufpe.br/revistas/ADED/article/view/2475): páginas 6-27 deduzidas do PDF (22 páginas a partir da 6), sem DOI nem ISSN na página da revista. -->

Essa diferença, porém, não decorre apenas da categoria administrativa. Rezende et al. (2022, p. 166-167), com base na literatura, apontam que as instituições públicas, mais concorridas, selecionam estudantes com desempenho mais alto, e que a renda familiar elevada favorece o acesso a elas, por permitir uma educação básica em escolas melhores. Os autores mostram também que a resposta "nenhum, pois meu curso é gratuito", sobre financiamento das mensalidades, tem correlação de 0,94 com estudar em instituição pública (REZENDE et al., 2022, p. 167). Rosa et al. (2021), com árvores de decisão sobre o ENADE de Ciência da Computação, concluem que características socioeconômicas, como renda familiar, escolaridade do pai e situação de trabalho, influenciam o desempenho em conjunto com a categoria administrativa e o turno do curso. Assim, os dois setores diferem também no turno dos cursos e nas formas de financiamento das mensalidades, que nas privadas incluem o FIES e as bolsas do ProUni.

Por isso, a categoria administrativa funciona ao mesmo tempo como um fator e como um resumo de vários outros. Separar essas duas leituras é um dos objetivos deste trabalho: verificar se as técnicas reproduzem a divisão entre os setores e identificar o que, entre as variáveis observadas, explica o desempenho além dela.

## 2.11 Trabalhos relacionados

Esta seção reúne estudos que aplicaram técnicas de mineração de dados ou modelos estatísticos aos microdados do ENADE, com prioridade para os da área de Computação e para os que tratam da categoria administrativa. Não se trata de uma revisão sistemática: os estudos foram escolhidos pela proximidade com o problema deste trabalho. O Quadro 1 resume cada um.

Araújo (2020) aplicou o processo de KDD aos microdados do ENADE 2017 para construir uma ferramenta web de exploração dos dados, que permite comparar cursos e instituições, acompanhada de um modelo de classificação do desempenho do estudante. Entre os algoritmos de árvore de decisão testados, o CART teve a maior acurácia (79,78%). A ferramenta foi avaliada por professores, estudantes e coordenadores por meio de um questionário on-line. Crispim Neto (2021) buscou as características institucionais com maior impacto no desempenho dos estudantes dos cursos de Tecnologia da Informação de instituições públicas, nas edições de 2014 e 2017, usando seleção de atributos (CfsSubsetEval); as questões mais relevantes pertenciam aos grupos de treinamento acadêmico e profissional e de planejamento didático, que reuniram mais de 65% dos atributos selecionados.

Rosa et al. (2021) fizeram um estudo longitudinal do ENADE de Ciência da Computação em 2011, 2014 e 2017 e concluíram que, entre os algoritmos testados, a árvore de decisão foi a que melhor classificou o desempenho dos estudantes, apontando a renda familiar, a escolaridade do pai e a situação de trabalho, em conjunto com a categoria administrativa e o turno, como fatores associados à nota. Rezende et al. (2022) analisaram os estudantes de Sistemas de Informação no ENADE 2017 com árvore de decisão e correlações; a resposta sobre curso gratuito foi a raiz da árvore, e a renda familiar teve relação positiva, mas fraca, com a nota. Guilhen (2024) aplicou regressão aos dados socioeconômicos dos estudantes de Engenharia no ENADE 2019: o modelo linear explicou 30% da variância da nota (\(R^2\) ajustado de 0,27), e algoritmos de *gradient boosting* ajustados por aprendizado de máquina automatizado foram usados para a previsão.

Araújo (2017) estimou regressões lineares e quantílicas com as notas dos estudantes no ENADE 2013 e concluiu que fatores socioeconômicos, como idade, sexo, raça e renda familiar, e características da instituição, como a região e a categoria pública ou privada, explicam parcialmente a variação das notas. O estudo mais próximo deste é o de Viana Filho e Carvalho (2025), que trabalharam no nível do curso: com os cursos de Computação do ENADE 2021, usaram correlação de Pearson, análise de variância e regressão linear múltipla sobre as médias das respostas ao questionário; a regressão explicou 32,1% da variação da nota (\(R^2\) de 0,321), e a categoria administrativa, a organização acadêmica e a região tiveram efeito significativo.

**Quadro 1 – Síntese dos trabalhos relacionados**

| Estudo | Dados | Técnica | Nível | Principal resultado |
|---|---|---|---|---|
| Araújo (2017) | ENADE 2013, todas as áreas | Regressão linear e quantílica | Estudante | Fatores socioeconômicos e categoria pública ou privada explicam parte da nota |
| Araújo (2020) | ENADE 2017 | Árvores de decisão (CART) e ferramenta web | Estudante | Acurácia de 79,78%; ferramenta avaliada por usuários |
| Crispim Neto (2021) | ENADE 2014 e 2017, TI, instituições públicas | Seleção de atributos | Estudante | Treinamento acadêmico e planejamento didático entre os atributos mais relevantes |
| Rosa et al. (2021) | ENADE 2011, 2014 e 2017, Ciência da Computação | Árvores de decisão e outros classificadores | Estudante | Renda, escolaridade do pai e trabalho, com categoria administrativa e turno |
| Rezende et al. (2022) | ENADE 2017, Sistemas de Informação | Árvore de decisão e correlação | Estudante | Curso gratuito na raiz da árvore; renda com relação fraca |
| Guilhen (2024) | ENADE 2019, Engenharia | Regressão linear e *gradient boosting* | Estudante | \(R^2\) de 0,30 no modelo linear |
| Viana Filho e Carvalho (2025) | ENADE 2021, Computação | Correlação, ANOVA e regressão linear | Curso | \(R^2\) de 0,321; efeito da categoria administrativa |
| Este trabalho | ENADE 2021, Ciência da Computação e Sistemas de Informação, Norte e Nordeste | Agrupamento, regressão e regras de associação, confrontados entre si | Curso | Seção 4 |

Fonte: elaborado pelo autor a partir dos trabalhos citados.

Os estudos confirmam a relevância da categoria administrativa e dos fatores socioeconômicos para o desempenho no ENADE. Em comum, cada um aplica uma técnica, ou uma família de técnicas, a uma pergunta própria, e a categoria administrativa entra como mais uma variável do modelo. Nenhum deles confronta técnicas diferentes entre si sobre a mesma base, nem usa a comparação entre públicas e privadas como linha de base para medir o que os modelos acrescentam a ela. Também é comum que o desempenho seja medido em uma única divisão entre treino e teste ou no próprio conjunto de ajuste. Este trabalho procura preencher essa lacuna, com a ressalva de que, ao contrário de Araújo (2020), não avaliou o artefato com usuários (seção 5).

---

# 3 MÉTODOS E PROCEDIMENTOS

## 3.1 Caracterização da pesquisa

A pesquisa é de natureza aplicada, com abordagem quantitativa, e usa dados secundários, públicos e anonimizados (seção 3.3), sem intervenção sobre os cursos. Ela foi conduzida em duas fases. Na fase exploratória, correspondente à construção do artefato, foram escolhidos as variáveis, os algoritmos e seus hiperparâmetros: compararam-se nove algoritmos de regressão e diferentes conjuntos de variáveis com validação cruzada de cinco partes, e definiram-se as variáveis do agrupamento e os parâmetros das regras de associação. Na fase de verificação, correspondente à avaliação, os critérios de decisão foram fixados por escrito antes da execução das análises (o alvo, o protocolo de validação, os modelos comparados, a regra de escolha do número de grupos e os limiares de cada teste de robustez) e não foram alterados depois de conhecidos os resultados (seção 3.8). A única mudança no artefato decorrente da verificação foi o aumento das inicializações do K-Means, de 10 para 50, depois que a varredura mostrou que a partição anterior era um ótimo local. As duas fases usaram os mesmos 161 cursos, porque o recorte não comporta uma amostra separada. Por isso, as medidas de desempenho são estimativas otimistas, e a verificação atesta a consistência dos resultados, não a sua generalização para outros cursos.

Nos termos de Hevner et al. (2004, p. 77), o MultiENADE é ao mesmo tempo um método e uma instanciação. O método é o processo de preparação dos dados, aplicação das três técnicas e verificação cruzada dos seus resultados; a instanciação é o sistema que implementa esse processo e publica os resultados no painel do EnadeX. Entre os critérios de avaliação propostos pelos autores (HEVNER et al., 2004, p. 85), foram avaliados a acurácia, pelo \(R^2\) e pelo MAE na validação cruzada; a consistência, pela convergência entre as técnicas e pela estabilidade do agrupamento; e a confiabilidade, pela reprodução dos resultados com sementes fixas. Os métodos de avaliação foram o experimental, com comparação contra modelos mais simples nas mesmas divisões dos dados e critérios fixados antes, e o descritivo, pela demonstração do artefato em uso (HEVNER et al., 2004, p. 86). A usabilidade, a adequação à organização e o teste em campo não foram avaliados (seção 3.9).

O Quadro 2 relaciona as seis atividades de Peffers et al. (2007) às seções deste artigo.

**Quadro 2 – Atividades da Design Science Research e seções do artigo**

| Atividade (PEFFERS et al., 2007) | No MultiENADE | Seções |
|---|---|---|
| 1. Identificação do problema e motivação | Fragmentação das análises do ENADE; diferença entre públicas e privadas que se sobrepõe a outros fatores | 1, 2.10, 2.11 |
| 2. Definição dos objetivos da solução | Verificar e qualificar a divisão entre públicas e privadas com três técnicas, com critérios fixados antes | 1, 3.8 |
| 3. Projeto e desenvolvimento | Arquitetura, preparação dos dados e construção dos três modelos (fase exploratória) | 3.2 a 3.7 |
| 4. Demonstração | Aplicação aos 161 cursos do recorte e consulta pelo painel | 4.1 a 4.5 |
| 5. Avaliação | Validação cruzada, comparação com modelos mais simples, estabilidade e robustez (fase de verificação) | 3.8, 3.9, 4.3 a 4.6 |
| 6. Comunicação | Este artigo e o painel público do EnadeX | Todo o artigo |

Fonte: elaborado pelo autor a partir de Peffers et al. (2007).

A identificação do problema parte da fragmentação das análises do ENADE e da sobreposição entre a categoria administrativa e outros fatores, descritas na Introdução e nas seções 2.10 e 2.11. O objetivo da solução é verificar e qualificar a divisão entre públicas e privadas com três técnicas sobre a mesma base, e os critérios que definem o sucesso dessa verificação foram fixados antes da execução (seção 3.8). O projeto e desenvolvimento corresponde à fase exploratória: a arquitetura (seção 3.2), a preparação dos dados (seções 3.3 e 3.4) e a construção dos três modelos (seções 3.5 a 3.7). A demonstração é a aplicação do artefato aos 161 cursos do recorte e a consulta dos resultados pelo painel (seções 4.1 a 4.5). A avaliação corresponde à fase de verificação (seções 3.8, 3.9 e 4.3 a 4.6). A comunicação é feita por este artigo e pelo painel público do EnadeX.

## 3.2 Arquitetura do MultiENADE

A Figura 1 mostra o fluxo de dados do MultiENADE, dos microdados do INEP ao painel do EnadeX. O processo tem quatro camadas: preparação, modelagem, publicação e visualização.

O código está em três repositórios públicos, com a versão usada neste artigo marcada pela *tag* `artigo-v1`: o sistema, com a preparação, a modelagem e a API (https://github.com/EnadeX/EnadeX_Backend); o painel (https://github.com/EnadeX/EnadeX_Frontend); e os scripts de verificação, com os resultados e as figuras deste artigo (https://github.com/EnadeX/MultiENADE_Analises). Os microdados do INEP não fazem parte dos repositórios e devem ser obtidos na fonte (seção 3.3).

**Figura 1 – Fluxo de dados do MultiENADE, dos microdados do INEP ao painel do EnadeX**

![Figura 1 – Fluxo de dados do MultiENADE, dos microdados do INEP ao painel do EnadeX](../../../MultiENADE_Analises/figuras/figura_arquitetura_multienade.png)

Fonte: elaborado pelo autor a partir dos repositórios EnadeX_Backend e EnadeX_Frontend.

Na preparação, os arquivos de texto do INEP são lidos pelas funções de `util_etl.py`, que aplicam o recorte já na leitura (seção 3.3). Cada arquivo usado tem um script de refino (`refino_arqN.py`), que seleciona as colunas, converte os tipos e grava o resultado em uma tabela de um banco PostgreSQL hospedado no Supabase (`tbl_arqN_2021`). O banco é a fonte comum dos três módulos de modelagem.

Na modelagem, cada técnica é um módulo independente, que lê do banco as tabelas de que precisa, monta a base no nível adequado (curso ou estudante), treina o modelo e grava os resultados: o agrupamento em `modelo_clusters.py`, a regressão em `modelo_regressao.py` e as regras em `modelo_associacao.py`. Os modelos treinados são salvos em arquivos joblib, e os resultados, em tabelas próprias no banco (`tbl_multi_enade_clusters`, `tbl_multi_enade_regressao`, `tbl_multi_enade_shap` e `tbl_multi_enade_associacao`).

Na publicação, os resultados são servidos por uma API FastAPI, sob o prefixo `/api/multienade`. Quatro endpoints de consulta (`GET relatorio-regressao`, `relatorio-cluster`, `relatorio-associacao` e `relatorio-shap`) leem as tabelas de resultados. Quatro endpoints de reprocessamento (`POST reprocessar/fontes`, `reprocessar/regressao`, `reprocessar/clusters` e `reprocessar/associacao`) executam em segundo plano a preparação ou um dos módulos, de modo que cada parte possa ser refeita sem recalcular as demais. Na visualização, o painel do EnadeX consome os endpoints de consulta (seção 4.1). O Quadro 3 resume os módulos, a responsabilidade de cada um e as tecnologias usadas.

**Quadro 3 – Módulos do MultiENADE, responsabilidades e tecnologias**

| Camada | Módulo (arquivo) | Responsabilidade | Tecnologias (versão) |
|---|---|---|---|
| Preparação | `util_etl.py` e `refino_arqN.py` (`multi_enade/refinamento_dados/`) | Leitura dos microdados, recorte, seleção de colunas e tipos, gravação no banco | Python 3.14, pandas 3.0, NumPy 2.4, cliente Supabase 2.33 |
| Modelagem: agrupamento | `modelo_clusters.py` (`multi_enade/modelos/mdl_clusters/`) | Base por curso, padronização, K-Means e PCA para visualização | scikit-learn 1.9, joblib 1.6 |
| Modelagem: regressão | `modelo_regressao.py` (`multi_enade/modelos/mdl_regressao/`) | Base por curso, alvo centrado, PCA econômica, Random Forest, validação e SHAP | scikit-learn 1.9, SHAP 0.54, joblib 1.6 |
| Modelagem: associação | `modelo_associacao.py` (`multi_enade/modelos/mdl_associacao/`) | Base por estudante, faixas de desempenho, Apriori e regras | mlxtend 0.25 |
| Publicação | `multi_enade_endpoints.py` (`multi_enade/`) | Endpoints de consulta e de reprocessamento | FastAPI 0.162, banco PostgreSQL (Supabase) |
| Visualização | `app/multienade/` (repositório EnadeX_Frontend) | Painel do MultiENADE no EnadeX | Next.js 16, React 19, Recharts 3 |

Fonte: elaborado pelo autor a partir do repositório EnadeX_Backend.

A escolha das tecnologias seguiu dois critérios: usar as bibliotecas de referência de cada técnica em Python e integrar o artefato à infraestrutura do EnadeX. O pandas e o scikit-learn concentram a preparação e os modelos; o scikit-learn oferece a validação cruzada e o encadeamento de etapas em um único modelo (Pipeline), que permite ajustar a PCA dentro de cada divisão (seção 3.6). O SHAP e o mlxtend oferecem as implementações dos valores SHAP para modelos de árvores e do Apriori. A API FastAPI, o banco no Supabase e o painel em Next.js são compartilhados com os demais subprojetos do EnadeX, o que permite que o MultiENADE apareça no mesmo portal. Separar a modelagem, que leva minutos, da consulta, que apenas lê tabelas prontas, mantém o painel rápido e permite refazer cada módulo de forma independente.

## 3.3 Recorte, dados e amostra

Foram utilizados os microdados do ENADE 2021 publicados pelo INEP (2022a) no portal de dados abertos (https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enade), na versão de 12 de setembro de 2022. O sistema usa 14 arquivos do pacote: o de cursos (`microdados2021_arq1`, com área, região e categoria administrativa), o de informações acadêmicas (`arq2`, com o turno), o de notas (`arq3`, com a situação do estudante no exame e a nota geral), o dos itens de percepção (`arq4`) e dez arquivos do Questionário do Estudante, um por pergunta (`arq10`, `arq14` a `arq19`, `arq21`, `arq25` e `arq30`, com as perguntas `QE_I04`, `QE_I08` a `QE_I13`, `QE_I15`, `QE_I19` e `QE_I24`). Uma análise complementar (seção 3.8) usou também o arquivo de idade (`arq6`).

<!-- PENDENTE: confirmar com o autor a data de obtenção dos microdados (cópia local veio de um zip do Drive baixado em 13/09/2026) e se a versão 12/09/2022 é a do pacote usado. -->

Os microdados são públicos e anonimizados pelo próprio INEP, que exclui as informações que permitiriam identificar os estudantes e separa os arquivos de modo a impedir a ligação entre eles no nível do estudante (seção 2.1). A pesquisa, portanto, não envolveu coleta de dados com pessoas nem acesso a dados identificados.

O recorte segue o ambiente de aplicação do artefato (seção 2.9). O problema que motiva o projeto EnadeX, compreender o desempenho de cursos de Computação no ENADE, parte do curso de Ciência da Computação do Centro Universitário Luterano de Palmas (TO). Por isso, a análise foi delimitada aos bacharelados de Computação avaliados na edição de 2021, Ciência da Computação (grupo 4004) e Sistemas de Informação (grupo 4006); os demais grupos da área naquela edição são de licenciatura ou de cursos superiores de tecnologia. Delimitou-se também a região em que o projeto se insere: como a região Norte isolada reunia apenas 50 cursos, número insuficiente para os modelos, incluiu-se o Nordeste, que faz divisa com o Tocantins. A edição de 2021 era a mais recente com microdados disponíveis para essas áreas quando o projeto começou. O recorte reúne, assim, 190 cursos e 6.303 estudantes inscritos.

Nem todo inscrito tem nota. Os microdados registram a situação de cada estudante no exame (`TP_PRES`), e só quem esteve presente e teve o resultado considerado válido pelo INEP (código 555) recebe a nota geral (`NT_GER`). No recorte, 4.498 inscritos estão nessa situação; os demais faltaram (1.376), tiveram a prova desconsiderada pela aplicadora (402), foram eliminados por participação indevida (21) ou faltaram por dupla graduação (6). Neste artigo, chama-se de **nota válida** a nota geral registrada e maior que zero. Ficam de fora, assim, mais 7 presentes com resultado válido que não têm nota geral registrada nos microdados e 3 com nota zero, o que deixa 4.488 estudantes com nota válida.

A partir do recorte, cada análise usa uma base, pelos motivos indicados em cada etapa:

- **190 cursos e 6.303 inscritos:** o recorte completo.
- **169 cursos e 4.488 estudantes com nota válida:** 21 cursos não têm nenhum estudante com nota válida e não podem ser analisados.
- **161 cursos e 4.464 estudantes, base da regressão e do agrupamento:** exige-se que o curso tenha pelo menos cinco estudantes com nota válida, para que a média do curso não dependa de um ou dois estudantes. Saem 8 cursos, que têm de um a quatro estudantes com nota válida (24 estudantes no total). Os 4.464 estudantes são os que formam a nota média de cada curso.
- **169 cursos e 4.657 estudantes, base da associação:** estudantes que responderam aos seis itens de percepção usados nas regras (seção 3.7), nos cursos com pelo menos um estudante com nota válida.

A base da associação difere das outras duas por dois motivos. O primeiro é que ela é formada por estudantes, e não por cursos, e os itens de percepção vêm do questionário do estudante, um arquivo dos microdados diferente do arquivo das notas. O questionário é respondido também por inscritos que não tiveram nota válida, e os arquivos dos microdados não permitem vincular as respostas de um mesmo estudante entre arquivos diferentes: o código do curso (`CO_CURSO`) é a única chave comum. Por isso não é possível manter apenas os respondentes que têm nota, e o número de estudantes da associação (4.657) é maior que o de estudantes com nota válida (4.488). O segundo motivo é que a faixa de desempenho dada a cada curso na associação foi calculada para todos os 169 cursos com alguma nota válida, sem a exigência de cinco estudantes usada nos outros dois modelos. Optou-se por usar os 169 cursos porque restringir a associação aos 161 cursos retiraria 28 dos 4.657 estudantes (0,6%).

A mesma limitação dos arquivos define o nível de cada análise. A regressão e o agrupamento foram feitos no nível do curso, com médias e proporções calculadas a partir de cada arquivo e unidas pelo código do curso. A associação foi feita no nível do estudante, apenas com itens de percepção de um mesmo arquivo, complementados por uma característica do curso, a faixa de desempenho.

O recorte é aplicado já na leitura dos dados, a partir do arquivo de cursos do INEP: ficam os cursos cuja área (`CO_GRUPO`) é 4004 ou 4006 e cuja região (`CO_REGIAO_CURSO`) é 1, Norte, ou 2, Nordeste. A função devolve o código de cada curso selecionado (`CO_CURSO`), que identifica o curso em todos os arquivos (Código 1).

**Código 1 – Seleção dos cursos do recorte**

```python
def obter_cursos_recorte(caminho_arq_1: str, grupos=("4004", "4006"), regioes=("1", "2")) -> pd.Series:
    dataf_arq1 = leitura_inicial_dados(caminho_arq_1, ["CO_CURSO", "CO_REGIAO_CURSO", "CO_GRUPO"])
    dataf_arq1 = dataf_arq1.dropna(how="all")
    dataf_arq1 = dataf_arq1[dataf_arq1["CO_REGIAO_CURSO"].isin(regioes)]
    dataf_arq1 = dataf_arq1[dataf_arq1["CO_GRUPO"].isin(grupos)]
    return dataf_arq1["CO_CURSO"]
```

Fonte: repositório EnadeX_Backend, arquivo multi_enade/refinamento_dados/util_etl.py.

A Tabela 1 mostra a composição dos 161 cursos. A amostra é quase equilibrada entre instituições públicas (74 cursos) e privadas (87 cursos), mas a proporção muda entre as áreas: em Ciência da Computação predominam os cursos públicos; em Sistemas de Informação, os privados.

**Tabela 1 – Cursos analisados por categoria administrativa e área**

| Categoria administrativa | Ciência da Computação | Sistemas de Informação | Total |
|---|---:|---:|---:|
| Pública federal | 28 | 27 | 55 |
| Pública estadual | 12 | 6 | 18 |
| Pública municipal | 1 | 0 | 1 |
| Privada com fins lucrativos | 24 | 47 | 71 |
| Privada sem fins lucrativos | 5 | 11 | 16 |
| **Total** | **70** | **91** | **161** |

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP).

A categoria administrativa (`CO_CATEGAD`) não entrou em nenhum dos modelos. Ela foi usada somente depois, para verificar se os resultados reproduzem a divisão entre instituições públicas e privadas (seção 3.8). Neste artigo, **setor** designa essa divisão, que reúne as cinco categorias administrativas em públicas (federais, estaduais e municipais) e privadas (com e sem fins lucrativos); as expressões "tipo de instituição" e "divisão entre públicas e privadas" têm o mesmo sentido.

## 3.4 Preparação dos dados e variável-alvo

A preparação incluiu seleção de colunas, conversão de tipos, tratamento de valores ausentes, agregação por curso, cálculo de proporções e codificação das variáveis categóricas e ordinais.

Nos 161 cursos analisados, 14,5% dos 5.848 inscritos não responderam ao Questionário do Estudante. A proporção é a mesma em todas as perguntas usadas, o que indica que a ausência é do questionário inteiro, e não de itens isolados. Esses inscritos foram excluídos pergunta a pergunta: as médias e proporções de cada curso foram calculadas com os estudantes que responderam à pergunta, que formam o denominador. O turno, que vem do arquivo de informações acadêmicas, não tem valores ausentes.

As perguntas categóricas foram transformadas em proporções: para cada curso, calculou-se a proporção de respondentes em cada alternativa (por exemplo, `QE_I11_A` é a proporção que escolheu a alternativa A da pergunta `QE_I11`). As perguntas ordinais, de renda familiar (`QE_I08`), situação financeira (`QE_I09`), situação de trabalho (`QE_I10`) e escolaridade do pai (`QE_I04`), foram convertidas em números pela ordem das alternativas (A = 0, B = 1 e assim por diante, de 0 a 6 na renda, de 0 a 5 na situação financeira e na escolaridade do pai e de 0 a 4 no trabalho), e a média desses códigos foi calculada por curso.

Nos itens de percepção, em escala de 1 ("discordo totalmente") a 6 ("concordo totalmente"), os códigos 7 ("não sei responder") e 8 ("não se aplica") foram tratados como ausentes, por não pertencerem à escala de concordância. Nos 161 cursos, isso afetou 52 respostas ao item `QE_I57` e 96 ao item `QE_I63`. O Código 2 mostra o filtro usado nos itens de percepção.

**Código 2 – Filtro dos itens de percepção em escala de 1 a 6**

```python
def _filtrar_likert(df: DataFrame, coluna: str) -> pd.Series:
    """Escala de concordância 1-6 (6=Concordo totalmente, resposta legítima);
    só 7 (Não sei responder) e 8 (Não se aplica) quebram a ordinalidade."""
    s = pd.to_numeric(df[coluna], errors='coerce')
    return s.where(~s.isin([7, 8]))
```

Fonte: repositório EnadeX_Backend, arquivo multi_enade/modelos/mdl_associacao/modelo_associacao.py.

A nota geral do ENADE (`NT_GER`) combina a formação geral (25%) e o componente específico da área (75%) (INEP, 2022b). Como as provas de Ciência da Computação e de Sistemas de Informação são diferentes, a nota bruta mistura duas escalas: a média nacional dos cursos é 35,61 pontos em Ciência da Computação (304 cursos) e 37,91 em Sistemas de Informação (364 cursos). Para que os modelos não aprendessem apenas a diferença entre as provas, a variável-alvo principal foi a **nota centrada por área** (`NT_GER_c`): a média de `NT_GER` dos estudantes do curso menos a média nacional dos cursos da mesma área, calculada com todos os cursos do país com pelo menos cinco estudantes. As duas são médias aritméticas simples: a do curso, das notas dos seus estudantes; a nacional, das médias dos cursos, com o mesmo peso para cada curso. Um valor de +3 indica um curso três pontos acima da média nacional da sua área.

No sistema, as duas médias nacionais ficam registradas no código e o alvo é calculado antes de cada treino (Código 3).

**Código 3 – Cálculo da nota centrada por área**

```python
MEDIA_NACIONAL_AREA = {'4004': 35.6128543859, '4006': 37.9142157510}

def _entradas_e_alvo(df_consolidado: DataFrame):
    x = df_consolidado[COLUNAS_DIRETAS + COLUNAS_ECONOMICAS]
    media_area = media_nacional_por_curso(df_consolidado['CO_CURSO'])
    y_centrado = df_consolidado['NT_GER'] - media_area   # NT_GER_c
    return x, y_centrado, media_area
```

Fonte: repositório EnadeX_Backend, arquivo multi_enade/modelos/mdl_regressao/modelo_regressao.py.

Para verificar se as conclusões dependem dessa escolha, todas as comparações da regressão (seção 3.8) foram repetidas com três alvos alternativos: a nota padronizada por área (escore z em relação aos cursos do país, seção 2.4), a combinação das notas de formação geral e de componente específico padronizadas separadamente e a nota bruta. O agrupamento não usa a nota, e a associação usa faixas da nota bruta, verificadas à parte (seção 3.7).

## 3.5 Construção do modelo de agrupamento

O agrupamento foi feito com o algoritmo K-Means sobre 23 variáveis por curso, padronizadas pelo escore z (`StandardScaler`). As variáveis são as proporções de estudantes do curso em cada resposta de três perguntas do questionário do estudante:

- `QE_I63`, "os ambientes e equipamentos destinados às aulas práticas foram adequados ao curso" (seis níveis de concordância);
- `QE_I15`, forma de ingresso por ação afirmativa (seis categorias, como cota por renda, por critério étnico-racial ou por ter estudado em escola pública);
- `QE_I11`, bolsa ou financiamento das mensalidades (onze categorias, como "nenhum, curso gratuito", "nenhum, curso não gratuito", FIES, ProUni integral e ProUni parcial).

As duas primeiras perguntas vêm da primeira versão do sistema, que agrupava os cursos pela avaliação da infraestrutura e pela forma de ingresso. A pergunta de financiamento foi acrescentada na fase exploratória, porque elevou o coeficiente de silhouette de 0,142 para 0,211 e ampliou a diferença de nota média entre os grupos extremos de 2,2 para 5,0 pontos (4,4 pontos com as 50 inicializações do modelo final). Esse segundo critério considerou a nota, que não entra na formação dos grupos, e favoreceu uma partição ligada ao desempenho. Como a resposta "nenhum, curso gratuito" (`QE_I11_A`) é quase equivalente à categoria administrativa (seção 3.6), incluir essa pergunta aproxima os grupos da divisão entre públicas e privadas. Por isso, a verificação refez o agrupamento sem ela (seção 3.8).

A nota (`NT_GER`) não entrou na formação dos grupos, para evitar circularidade entre a formação dos grupos e a sua interpretação pelo desempenho, e foi usada apenas para caracterizá-los depois. Para a visualização no painel, os cursos são projetados nos dois primeiros componentes de uma PCA das 23 variáveis padronizadas (seção 4.1).

O número de grupos foi escolhido por varredura de \(k\) entre 2 e 8. Para cada \(k\), o K-Means foi executado com 20 sementes aleatórias diferentes, cada uma com 10 inicializações (`n_init = 10`, o valor então usado pelo sistema). Foram medidas a **estabilidade**, como a média do ARI entre todos os pares de partições obtidas com sementes diferentes, e a **qualidade da separação**, pelo coeficiente de silhouette (seção 2.4).

A regra, fixada antes da execução, foi considerar elegíveis os valores de \(k\) com estabilidade de pelo menos 0,80 e escolher, entre eles, o de maior silhouette, mantendo \(k=3\) se a diferença para o melhor fosse menor que 0,02. Os limiares de 0,80 e de 0,02 são convenções deste trabalho, fixadas antes da execução, e não valores derivados da literatura. O valor 3 é o padrão da regra porque era o número de grupos em uso no sistema ao fim da fase exploratória; a tolerância evita alterar o artefato por uma diferença pequena de silhouette. O modelo final usa 50 inicializações do K-Means (`n_init = 50`), com centros iniciais escolhidos pelo método k-means++, o padrão do scikit-learn, e semente fixa (42). Com menos inicializações, o algoritmo pode parar em soluções diferentes conforme a semente; com 50, a mesma solução, a de menor soma das distâncias aos centros, foi obtida de forma consistente.

O Código 4 mostra a padronização das 23 variáveis e o K-Means com as 50 inicializações.

**Código 4 – Padronização e K-Means (trechos)**

```python
N_INICIALIZACOES = 50

df_matematica = df_dados.drop(columns=['CO_CURSO', 'QT_ALUNOS', 'NT_GER'])
scaler = StandardScaler()
dados_padronizados = scaler.fit_transform(df_matematica)
kmeans = KMeans(n_clusters=num_clusters, random_state=42, n_init=N_INICIALIZACOES)
kmeans.fit(dados_padronizados)
```

Fonte: repositório EnadeX_Backend, arquivo multi_enade/modelos/mdl_clusters/modelo_clusters.py.

## 3.6 Construção do modelo de regressão

O modelo de regressão estima a nota centrada do curso a partir de 14 variáveis, descritas no Quadro 4. As variáveis e o algoritmo resultaram da fase exploratória, conduzida sobre os mesmos 161 cursos. Ela partiu de quatro variáveis originais do sistema, com as quais o \(R^2\) em validação cruzada de cinco partes ficou próximo de zero (0,12). Ajustar apenas os hiperparâmetros quase não alterou esse valor (0,13), enquanto trocar as variáveis o elevou a 0,18 com nove variáveis novas e a 0,22 com as 13 reunidas: a maior parte do ganho veio da escolha das variáveis, e não do ajuste dos hiperparâmetros. Em seguida, nove algoritmos (regressão linear, Ridge, Lasso, Elastic Net, árvore de decisão, Random Forest, Gradient Boosting, KNN e SVR) foram comparados com busca em grade de hiperparâmetros (`GridSearchCV`) e validação cruzada de cinco partes. O conjunto de variáveis candidatas foi então ampliado até 93 colunas, e uma seleção por importância, calculada apenas nos cursos de treino, indicou 15 variáveis como o tamanho de melhor desempenho em validação cruzada. Como a seleção foi feita na mesma amostra, o \(R^2\) é uma estimativa otimista. Os números desta fase vêm da sua reconstrução (seção 3.9).

A comparação dos nove algoritmos foi repetida nas condições finais: nota centrada, as 14 variáveis do modelo e as 50 divisões da validação cruzada repetida (seção 3.8), com a grade de cada algoritmo escolhida nessas mesmas divisões. O Random Forest teve o maior \(R^2\) médio (0,49), seguido do KNN (0,48) e do Gradient Boosting (0,46); os modelos lineares ficaram entre 0,36 e 0,44, e a árvore de decisão isolada, em 0,23. Pelo critério da seção 3.8 (ganho médio de pelo menos 0,05, positivo em pelo menos 40 das 50 divisões), porém, o Random Forest só supera a árvore isolada: contra os demais, a diferença é pequena ou não se repete em divisões suficientes (ele fica à frente em 31 a 39 das 50), como também ocorre na comparação com o modelo 3L (seção 4.4). Além disso, como as variáveis foram selecionadas pela importância no próprio Random Forest, a comparação o favorece. A escolha do algoritmo, portanto, não se apoia numa vantagem clara de desempenho: o Random Forest foi mantido por ter a maior média, por já ser o algoritmo do sistema e por permitir o cálculo dos valores SHAP pelo método específico para árvores (seção 3.8). O resultado reforça o da etapa anterior: a escolha das variáveis pesou mais do que a do algoritmo.

Três das 15 variáveis, as econômicas ordinais (`QE_I08`, renda familiar; `QE_I09`, situação financeira; `QE_I10`, situação de trabalho), foram condensadas por PCA, o que deixou o modelo com 14 variáveis. A condensação foi adotada porque as três usam escalas ordinais semelhantes, descrevem a mesma condição de fundo e já tinham, separadas, relação forte com a nota. O primeiro componente (`PCA_ECON_1`) explica 71,0% da variância das três e tem cargas positivas em todas, maiores em trabalho e situação financeira. Valores altos indicam cursos em que os estudantes trabalham mais horas, contribuem mais para o sustento da família e têm maior renda familiar. Por isso, ele é chamado aqui de **índice de trabalho e renda**. O segundo componente (`PCA_ECON_2`, 23,7%) separa a renda familiar das outras duas.

**Quadro 4 – Variáveis do modelo de regressão (médias ou proporções por curso)**

| Variável | Descrição | Bloco |
|---|---|---|
| `QE_I11_A` | Proporção sem bolsa ou financiamento em curso gratuito | Substitutas do tipo de instituição |
| `QE_I13_A` | Proporção sem nenhuma bolsa acadêmica | Substitutas do tipo de instituição |
| `QE_I13_B` | Proporção com bolsa de iniciação científica | Substitutas do tipo de instituição |
| `QE_I13_D` | Proporção com bolsa de monitoria ou tutoria | Substitutas do tipo de instituição |
| `QE_I12_A` | Proporção sem auxílio de permanência | Substitutas do tipo de instituição |
| `CO_TURNO_GRADUACAO_4` | Proporção de estudantes no turno noturno | Substitutas do tipo de instituição |
| `PCA_ECON_1` | Índice de trabalho e renda (1º componente de `QE_I08`, `QE_I09` e `QE_I10`) | Índice econômico |
| `PCA_ECON_2` | 2º componente econômico (renda familiar em contraste com trabalho) | Índice econômico |
| `QE_I04_media` | Escolaridade média do pai (0 = nenhuma; 5 = pós-graduação) | Demais |
| `QE_I19_B` | Proporção cujo maior incentivo para cursar veio dos pais | Demais |
| `QE_I24_A` | Proporção que estudou idioma estrangeiro na própria instituição | Demais |
| `QE_I15_C` | Proporção que ingressou por cota de renda | Demais |
| `QE_I15_E` | Proporção que ingressou por cota com dois ou mais critérios | Demais |
| `QE_I57` | Concordância média com "os professores demonstraram domínio dos conteúdos" (1 a 6) | Demais |

Fonte: elaborado pelo autor a partir do dicionário de variáveis do ENADE 2021 (INEP).

O bloco de **substitutas do tipo de instituição** reúne as seis variáveis com correlação de pelo menos 0,59 (em valor absoluto) com o indicador de instituição pública. A mais forte é `QE_I11_A`, com correlação de 0,986: em cursos públicos quase todos os estudantes respondem "curso gratuito". Assim, embora a categoria administrativa não esteja entre as variáveis, o modelo recebe uma informação quase equivalente a ela.

O modelo final é um Random Forest com 200 árvores, profundidade máxima 5, `min_samples_split = 10`, `min_samples_leaf = 2` e treino ponderado pelo número de estudantes de cada curso (`QT_ALUNOS`), pelo mesmo motivo dos mínimos quadrados ponderados: as médias de cursos maiores são mais precisas (seção 2.3). Em cada divisão, todas as 14 variáveis são consideradas (`max_features = 1.0`, o padrão do scikit-learn para regressão, mantido no modelo final). O número de árvores, a profundidade e o `min_samples_leaf` vieram da busca em grade da fase exploratória; o `min_samples_split = 10` já era usado pelo sistema e foi mantido. A grade exata de valores testados não foi preservada.

O PCA econômico e o Random Forest formam um único modelo (Pipeline). Assim, em cada avaliação, o PCA é ajustado apenas com os cursos de treino, o que evita o vazamento de dados (seção 2.7), e o treino é ponderado pelo número de estudantes (Código 5).

**Código 5 – Modelo de regressão: PCA econômico e Random Forest (trechos)**

```python
def _criar_pipeline() -> Pipeline:
    bloco_economico = Pipeline([('padroniza', StandardScaler()),
                                ('pca', PCA(n_components=2, random_state=42))])
    pre = ColumnTransformer([('direto', 'passthrough', COLUNAS_DIRETAS),
                             ('econ', bloco_economico, COLUNAS_ECONOMICAS)])
    return Pipeline([('pre', pre), ('rf', _criar_random_forest())])

modelo = _criar_pipeline()
modelo.fit(x.iloc[idx_tr], y.iloc[idx_tr], rf__sample_weight=pesos.iloc[idx_tr].to_numpy())
```

Fonte: repositório EnadeX_Backend, arquivo multi_enade/modelos/mdl_regressao/modelo_regressao.py.

Na fase de verificação, o desempenho foi medido por **validação cruzada repetida** (seção 2.7): os 161 cursos foram divididos em cinco partes, sem estratificação por área ou setor, o modelo foi treinado em quatro e avaliado na quinta, e esse ciclo foi repetido com 10 embaralhamentos diferentes (sementes 0 a 9), totalizando 50 avaliações. As métricas são o \(R^2\) e o MAE, em pontos da nota, calculados sem ponderação: embora o treino seja ponderado, cada curso pesa o mesmo na avaliação.

Uma parte da variação das médias dos cursos é apenas ruído de amostragem, porque muitos cursos têm poucos estudantes (seção 2.7). Para estimar o \(R^2\) máximo alcançável com esse alvo, calculou-se, para cada curso, a variância de amostragem da sua média, igual à variância das notas dos seus estudantes (\(s_i^2\)) dividida pelo número de estudantes (\(n_i\)). A média dessas variâncias entre os cursos, dividida pela variância do alvo entre os cursos, é a fração da variância que é ruído, e o teto é o seu complemento:

\[ R^2_{\text{máx}} = 1 - \frac{\frac{1}{m}\sum_{i=1}^{m} s_i^2 / n_i}{\operatorname{Var}(y)} \approx 0{,}82 \]

em que \(m = 161\) é o número de cursos e \(y\) é a nota centrada. Esse valor é uma aproximação: supõe que toda a variância restante seria previsível com as variáveis certas.

Na fase exploratória, o desempenho era medido em uma única divisão de 128 cursos para treino e 33 para teste, que resultou em \(R^2 = 0{,}498\) com a nota bruta. Como esse valor depende de qual divisão foi sorteada (seção 2.7), na fase de verificação o mesmo procedimento foi repetido em 100 divisões diferentes, para situar o 0,498 entre os resultados possíveis. Cada divisão separou 80% dos cursos para treino e 20% para teste, sem estratificação, com as sementes 0 a 99, mantendo o modelo, a nota bruta e a PCA ajustada com todos os cursos, como na fase exploratória. O procedimento foi repetido com a PCA ajustada apenas nos cursos de treino.

## 3.7 Construção das regras de associação

A análise de associação verifica se as percepções dos estudantes sobre o curso se associam ao desempenho do curso. Ela foi realizada no nível do estudante, com seis itens de percepção do mesmo arquivo de respostas, todos na escala de 1 a 6:

- `QE_I57`, os professores demonstraram domínio dos conteúdos (nas regras, `professores_dominio`);
- `QE_I61`, a infraestrutura das salas de aula foi adequada (`infra_salas`);
- `QE_I34`, o curso desenvolveu o pensamento crítico (`formacao_critica`);
- `QE_I44`, houve oportunidades de iniciação científica (`oportunidades_ic`);
- `QE_I30`, houve experiências de aprendizagem inovadoras (`metodologia_inovadora`);
- `QE_I56`, os professores estavam disponíveis fora do horário das aulas (`profs_disponibilidade`).

A cada estudante foi acrescentada a faixa de desempenho do seu curso (baixo, médio ou alto), obtida dividindo os 169 cursos em tercis da nota média. A faixa é, portanto, uma característica do curso, e não a nota do estudante. Nas regras, cada item aparece com o nome entre parênteses acima seguido do nível de concordância (por exemplo, `formacao_critica_5` indica a resposta 5 ao item `QE_I34`), e a faixa aparece como `desempenho_baixo`, `desempenho_medio` ou `desempenho_alto`.

As regras foram geradas pelo algoritmo Apriori (AGRAWAL; SRIKANT, 1994), com suporte mínimo de 0,03 e confiança mínima de 0,50 (seção 2.5). O limite de três itens por regra é aplicado depois da geração, como filtro, e não como restrição do algoritmo: das 2.417 regras geradas, 377 têm até três itens. Entre elas, são publicadas as 50 de maior lift, com desempate pela confiança. O limite de 50 mantém a lista legível no painel, já que muitas regras repetem a mesma relação com os itens em outra ordem.

Os limiares foram escolhidos na fase exploratória, com uma validação em duas metades da base: os estudantes foram divididos ao acaso em duas metades (semente 42), sem separar os cursos, e as regras foram geradas em cada metade. Na configuração adotada, seis regras se repetiram nas duas metades, com lift entre 1,23 e 1,49, e cinco delas envolviam a resposta máxima sobre oportunidades de iniciação científica. Como as duas metades compartilham os mesmos cursos, elas não são independentes: a repetição das regras indica estabilidade dentro desta base, e não generalização para outros cursos.

O Código 6 mostra a divisão dos cursos em faixas de desempenho e a geração das regras.

**Código 6 – Faixas de desempenho e regras de associação (trechos)**

```python
media_por_curso = df.groupby('CO_CURSO')['NT_GER'].mean()
return pd.qcut(media_por_curso, q=3, labels=['desempenho_baixo', 'desempenho_medio', 'desempenho_alto'])

df_binario = pd.get_dummies(base, columns=nomes_itens + ['desempenho'], dtype=bool).drop(columns=['CO_CURSO'])
itemsets_frequentes = apriori(df_binario, min_support=suporte_minimo, use_colnames=True)
regras = association_rules(itemsets_frequentes, metric="confidence", min_threshold=confianca_minima)
```

Fonte: repositório EnadeX_Backend, arquivo multi_enade/modelos/mdl_associacao/modelo_associacao.py.

Para verificar se o uso da nota bruta nos tercis afetava o resultado, as faixas foram recalculadas dentro de cada área com a nota centrada (resultado na seção 4.5).

## 3.8 Verificação entre as técnicas

A verificação procurou responder a duas perguntas: os resultados das três técnicas reproduzem a divisão entre instituições públicas e privadas? E o que eles mostram além dela? Os critérios de cada teste foram definidos antes da execução das análises e não foram alterados depois de conhecidos os resultados.

**Agrupamento.** A partição foi comparada com a categoria administrativa pelo ARI. Para saber de quais perguntas vem a separação, o agrupamento foi refeito sem `QE_I11` e com cada pergunta isoladamente. Foi definido que a separação "continua" sem `QE_I11` se o ARI com a categoria ficasse acima de 0,50 e "some" se ficasse abaixo de 0,20.

**Regressão.** O modelo foi comparado com uma escada de modelos mais simples, todos avaliados nas mesmas 50 divisões da validação cruzada:

- **0:** a média da nota (nenhuma variável);
- **1:** só o indicador de instituição pública, em regressão linear, que corresponde à análise tradicional público × privado;
- **2:** o indicador de instituição pública e os dois componentes econômicos, em regressão linear;
- **3:** o modelo final (Random Forest com as 14 variáveis);
- **3L:** as mesmas 14 variáveis em regressão linear, para medir o efeito do algoritmo;
- **4:** o modelo final acrescido da categoria administrativa, com as cinco categorias como variáveis indicadoras, para saber se ela traz informação que as 14 variáveis não têm;
- **5:** o modelo final sem as seis substitutas do tipo de instituição.

Os modelos lineares (1, 2 e 3L) foram ajustados por mínimos quadrados ponderados, com os mesmos pesos do modelo final (`QT_ALUNOS`); nos modelos 2 e 3L, a PCA econômica também foi ajustada dentro de cada divisão. Considerou-se que um modelo supera outro quando o ganho médio de \(R^2\) é de pelo menos 0,05 e o ganho é positivo em pelo menos 40 das 50 divisões. Diferenças que não atendem às duas condições foram tratadas como empate. Os limiares deste e dos demais testes (ganho de 0,05 em 40 de 50 divisões; ARI de 0,50 e de 0,20) são convenções adotadas neste trabalho, fixadas antes da execução, e não testes de significância estatística.

Além do \(R^2\) geral, foi calculado o \(R^2\) **dentro de cada setor**: a parte da variação da nota entre os cursos públicos, e entre os privados, explicada pelas previsões feitas fora do treino. Um modelo que só soubesse se o curso é público ou privado teria \(R^2\) zero dentro de cada setor; o que passa disso é explicação além da categoria.

**Direção dos efeitos.** A direção e o tamanho do efeito de cada variável foram obtidos com valores SHAP (LUNDBERG; LEE, 2017) calculados fora do treino. Em cada uma das 50 divisões, o modelo treinado em quatro partes explica as previsões dos cursos da parte deixada de fora, e cada curso recebe a média dos seus valores nas 10 repetições. Como a PCA é refeita em cada divisão e o sinal de um componente é arbitrário, o sinal dos componentes foi alinhado ao do ajuste com todos os cursos, para que valores altos de `PCA_ECON_1` indiquem sempre mais trabalho e renda. Por causa dos limites do SHAP com variáveis correlacionadas (seção 2.6), as contribuições foram somadas nos três blocos do Quadro 4, e a importância de cada bloco é a média, entre os cursos, do valor absoluto dessa soma. O efeito típico de cada variável é a diferença entre a contribuição média dos cursos do quartil mais alto e a dos cursos do quartil mais baixo dessa variável. As contribuições dos blocos também foram somadas em cada grupo do agrupamento, para ver em que nível cada bloco atua.

No sistema, os valores SHAP publicados no painel são calculados de forma mais simples: sobre o Random Forest final, treinado com todos os 161 cursos, e nesses mesmos cursos (Código 7). Esse cálculo descreve o modelo publicado, mas inclui o seu ajuste aos cursos de treino (seção 2.6). Por isso, os resultados da seção 4.4 usam o cálculo fora do treino descrito acima.

**Código 7 – Cálculo dos valores SHAP no sistema (trecho)**

```python
explainer = shap.TreeExplainer(modelo_treinado)
shap_values = explainer.shap_values(X)
importancia_media = np.abs(shap_values).mean(axis=0)
```

Fonte: repositório EnadeX_Backend, arquivo multi_enade/modelos/mdl_regressao/modelo_regressao.py.

**Associação.** Verificou-se se os itens de percepção variam entre as faixas de desempenho, pela razão entre a proporção de cada resposta dentro de uma faixa e a proporção na base inteira (1 indica ausência de associação); se as regras que envolvem desempenho dependem da faixa, comparando a confiança da mesma regra nas três faixas; e se a percepção, agregada por curso, se correlaciona com a nota centrada (correlação de Spearman).

**Análises complementares.** Duas análises sem critério de decisão foram previstas no plano de verificação. A primeira retira apenas `QE_I11_A`, a variável quase idêntica à categoria administrativa, para saber se a regressão depende de um único item, como o agrupamento. A segunda mede as respostas repetidas nos itens de percepção (seção 2.8), contando os estudantes que deram a mesma resposta aos seis itens da associação, em cada faixa de desempenho. Uma terceira análise, decidida depois de conhecidos os resultados, verificou de qual componente do índice de trabalho e renda vem a sua associação com a nota: a correlação de Spearman da nota centrada com o índice, com cada uma das três variáveis econômicas, com a idade média dos estudantes (do arquivo de idade) e com a proporção no turno noturno, nos 161 cursos e dentro de cada setor. As três são descritivas e servem à discussão.

## 3.9 Avaliação do artefato

A avaliação realizada foi de natureza computacional e empírica, pelos métodos experimental e descritivo (HEVNER et al., 2004, p. 86): validação cruzada repetida, comparação com modelos mais simples, varredura do número de grupos com teste de estabilidade, testes de robustez com alvos alternativos e sem a variável de financiamento, validação das regras em metades da base e demonstração do artefato em uso (seção 4.1). As análises de verificação foram implementadas em scripts versionados, disponíveis no repositório MultiENADE_Analises (seção 3.2), que apenas leem os dados e conferem, antes de qualquer medida, se reproduzem os resultados publicados pelo sistema. Os scripts originais da fase exploratória não foram preservados. Ela foi reconstruída a partir da documentação do processo, em scripts versionados no mesmo repositório, que refazem cada etapa da regressão, do agrupamento e das regras de associação. A reconstrução reproduziu os números documentados a partir da ampliação das variáveis, inclusive as mesmas 15 variáveis selecionadas, na mesma ordem, e os mesmos valores de silhouette e de regras, o que indica que o processo é reproduzível. As etapas iniciais da regressão não coincidiram: a documentação registra \(R^2 = -0{,}139\) para as quatro variáveis originais, valor compatível com uma medida feita antes da correção do tratamento dos itens de percepção (seção 3.4), que descartava a resposta "concordo totalmente"; com esse tratamento antigo, a reconstrução obtém −0,155. Por isso, os números das etapas iniciais citados na seção 3.6 são os da reconstrução. A interface do painel tem testes automatizados de navegador, que verificam, com respostas simuladas da API, se a página abre sem erros, se atende a regras de acessibilidade e se o leiaute se mantém; eles testam a interface, e não os resultados dos modelos.

Não foram realizados avaliação com especialistas ou usuários, testes formais de usabilidade, questionários de utilidade percebida nem teste em campo, no ambiente de aplicação (HEVNER, 2007). A avaliação do artefato é, portanto, restrita ao comportamento computacional, à consistência dos resultados e à capacidade de produzir padrões interpretáveis.

## 3.10 Ameaças à validade

As principais ameaças à validade deste trabalho, tratadas ao longo das seções anteriores, são reunidas a seguir.

- **Validade interna:** as fases exploratória e de verificação usaram os mesmos 161 cursos (seção 3.1), e a escolha das variáveis da regressão e da pergunta de financiamento do agrupamento considerou a nota (seções 3.5 e 3.6); as medidas de desempenho são, por isso, otimistas. Os limiares de decisão são convenções do trabalho, ainda que fixados antes da execução (seção 3.8).
- **Validade de construto:** a nota centrada reúne duas provas diferentes (seção 3.4); a resposta de financiamento `QE_I11_A` é quase equivalente à categoria administrativa (seção 3.6); o índice de trabalho e renda condensa três variáveis, e o seu nome resume a leitura das cargas da PCA (seção 3.6); e os itens de percepção estão sujeitos ao efeito halo e às respostas repetidas (seção 2.8).
- **Validade de conclusão:** a amostra de 161 cursos produz oscilação do \(R^2\) entre as divisões da validação (seção 4.4); os grupos do agrupamento são pouco separados (seção 4.3); as metades usadas para validar as regras compartilham cursos (seção 3.7); e as regras não passaram por teste formal de significância.
- **Validade externa:** o recorte segue o ambiente de aplicação (seção 3.3) e se restringe a uma edição aplicada durante a pandemia; a exclusão de 29 dos 190 cursos, sem estudantes com nota válida ou com menos de cinco, e dos 14,5% de inscritos sem questionário pode reduzir a representatividade dos cursos pequenos; e as conclusões valem no nível do curso, e não do estudante (seção 2.8).

---

# 4 RESULTADOS E DISCUSSÕES

## 4.1 O MultiENADE em uso

O MultiENADE está em funcionamento como um dos componentes do painel do EnadeX. A página do componente informa a base consultada (ENADE 2021) e o número de cursos na amostra e organiza os resultados em três abas, uma por técnica: modelagem supervisionada, agrupamento de perfis e regras de associação. Cada aba é acompanhada de uma seção de metodologia, que descreve em linguagem simples como o resultado foi produzido, e de uma seção com o dicionário das variáveis exibidas.

A aba de agrupamento (Figura 2) mostra os 161 cursos projetados nos dois primeiros componentes da PCA das 23 variáveis do agrupamento, coloridos pelo grupo, com o nome e o número de cursos de cada grupo. Os nomes descrevem o perfil de financiamento dos cursos e são calculados a partir das proporções de `QE_I11` em cada grupo (seção 4.3).

**Figura 2 – Aba de agrupamento do painel do MultiENADE**

![Figura 2 – Aba de agrupamento do painel do MultiENADE](../../../MultiENADE_Analises/figuras/figura_8_painel_agrupamento.png)

Fonte: painel do EnadeX, captura de tela feita pelo autor.

A aba de modelagem supervisionada apresenta o \(R^2\), o MAE e a raiz do erro quadrático médio (RMSE, seção 2.7) do modelo publicado, um gráfico de dispersão entre o índice de trabalho e renda e a nota geral, com a categoria de cada curso, e a importância das variáveis pelos valores SHAP. Como o modelo publicado é ajustado com todos os cursos, esses indicadores medem o ajuste aos próprios dados e são maiores que os da validação cruzada (\(R^2\) de 0,775, contra 0,49); por isso, o painel os identifica como "ajuste em 161 cursos, incluindo o treino", e a seção de metodologia informa o resultado da validação cruzada. No painel, o índice de trabalho e renda aparece com o nome de índice socioeconômico. A aba de regras lista as 50 regras publicadas, com antecedente, consequente, suporte, confiança e lift.

As mesmas informações estão disponíveis diretamente na API, em formato JSON. O endpoint `GET /api/multienade/relatorio-cluster`, por exemplo, devolve, para cada curso, as proporções usadas no agrupamento, a nota geral, o grupo atribuído, o nome do grupo e as coordenadas da projeção usadas no gráfico. Os endpoints de reprocessamento permitem refazer a preparação ou um dos modelos quando os dados ou os parâmetros mudam (seção 3.2).

Esse resultado corresponde ao primeiro objetivo específico: o processo de preparação e integração dos dados está implementado e alimenta os três modelos e o painel. Algumas funcionalidades previstas na proposta do ecossistema EnadeX, como a comparação integrada entre as técnicas na mesma tela, a exportação de relatórios em PDF e os filtros por ano e região, não foram implementadas, e o painel cobre apenas o recorte deste trabalho.

## 4.2 A diferença entre públicas e privadas na amostra

Antes dos modelos, a Tabela 2 mostra o tamanho da diferença entre cursos públicos e privados, medida diretamente nas médias dos cursos. Os cursos públicos têm notas mais altas nas duas áreas, mas a diferença é bem maior em Ciência da Computação (7,8 pontos) do que em Sistemas de Informação (2,8 pontos). Os valores do recorte Norte e Nordeste são muito próximos dos calculados para o país inteiro, o que indica que a diferença não é uma particularidade da amostra.

**Tabela 2 – Nota geral média dos cursos por área e tipo de instituição**

| Área | Recorte: públicas | Recorte: privadas | Recorte: diferença | Brasil: diferença |
|---|---:|---:|---:|---:|
| Ciência da Computação | 39,32 | 31,56 | 7,76 | 8,71 |
| Sistemas de Informação | 40,10 | 37,27 | 2,83 | 2,85 |

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP). Média simples das médias dos cursos com pelo menos cinco estudantes; Brasil = 668 cursos das duas áreas.

Na nota centrada, os cursos públicos ficam em média 3,0 pontos acima da média nacional da área, e os privados, 1,8 ponto abaixo. A diferença é real, mas a variação dentro de cada setor é maior do que ela: o desvio-padrão é de 5,9 pontos entre os cursos públicos e de 5,3 entre os privados. Por isso, saber apenas se o curso é público ou privado prevê mal a sua nota (seção 4.4).

## 4.3 O agrupamento reproduz a divisão entre públicas e privadas

A varredura do número de grupos indicou \(k=3\) (Figuras 3 e 4). Apenas \(k=2\) e \(k=3\) foram estáveis (concordância média entre sementes de 0,98 e 0,97); a partir de \(k=4\), a partição muda conforme a semente (estabilidade de 0,75 ou menos). Entre os dois estáveis, \(k=3\) teve o maior silhouette (0,212, contra 0,191).

**Figura 3 – Estabilidade do agrupamento para k de 2 a 8**

![Figura 3 – Estabilidade do agrupamento para k de 2 a 8](../../../MultiENADE_Analises/figuras/figura_1_estabilidade_k.png)

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP).

**Figura 4 – Silhouette do agrupamento para k de 2 a 8**

![Figura 4 – Silhouette do agrupamento para k de 2 a 8](../../../MultiENADE_Analises/figuras/figura_2_silhouette_k.png)

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP).

A Tabela 3 cruza os três grupos com a categoria administrativa, que não participou da sua formação. A coincidência é quase completa: um grupo reúne 73 dos 74 cursos públicos e os outros dois são formados por cursos privados, com uma exceção em cada lado. O ARI entre a partição e a divisão pública × privada é de 0,855.

**Tabela 3 – Grupos formados pelo K-Means por categoria administrativa**

| Categoria administrativa | Públicas gratuitas | Privadas pagas ou com FIES | Privadas com ProUni parcial | Total |
|---|---:|---:|---:|---:|
| Pública federal | 55 | 0 | 0 | 55 |
| Pública estadual | 18 | 0 | 0 | 18 |
| Pública municipal | 0 | 1 | 0 | 1 |
| Privada com fins lucrativos | 1 | 65 | 5 | 71 |
| Privada sem fins lucrativos | 0 | 13 | 3 | 16 |
| **Cursos** | **74** | **79** | **8** | **161** |
| Estudantes | 2.481 | 1.863 | 120 | 4.464 |
| Nota geral média | 39,71 | 35,27 | 35,91 | – |
| Nota centrada média | +3,04 | −1,77 | −2,01 | – |

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP).

Os nomes dos grupos descrevem o perfil de financiamento, e não o desempenho. No primeiro grupo, 96% dos estudantes, em média, declaram estudar em curso gratuito sem financiamento. No segundo, predominam estudantes que pagam o curso sem bolsa (30%) ou com FIES (19%). O terceiro reúne oito cursos privados de Sistemas de Informação do Nordeste em que 41% dos estudantes têm ProUni parcial e 29% combinam ProUni parcial e FIES. As duas exceções da Tabela 3 confirmam que o critério é o financiamento. O curso privado do primeiro grupo tem 73% dos estudantes com ProUni integral, ou seja, sem pagar mensalidade. O curso municipal aparece com os privados porque é pago: 51% dos estudantes declaram curso não gratuito sem bolsa.

O teste sem a pergunta de financiamento mostra de onde vem essa separação (Tabela 4 e Figura 5). Sem `QE_I11`, o ARI com a divisão pública × privada cai para 0,142, abaixo do limite de 0,20 fixado antes da análise: a separação some. As perguntas de aulas práticas e de ação afirmativa, sozinhas, produzem grupos estáveis, mas sem relação com o tipo de instituição. A pergunta de financiamento, sozinha, reproduz quase a mesma partição do modelo completo (ARI de 0,963 com ela).

**Tabela 4 – Concordância com a divisão pública × privada conforme as perguntas usadas**

| Perguntas usadas no agrupamento | ARI com pública × privada | Silhouette |
|---|---:|---:|
| Todas (aulas práticas, ação afirmativa e financiamento) | 0,855 | 0,212 |
| Sem financiamento (aulas práticas e ação afirmativa) | 0,142 | 0,142 |
| Só aulas práticas (`QE_I63`) | 0,059 | 0,300 |
| Só ação afirmativa (`QE_I15`) | 0,110 | 0,265 |
| Só financiamento (`QE_I11`) | 0,868 | 0,470 |

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP). Em todos os casos, \(k=3\), 50 inicializações e semente 42.

**Figura 5 – Concordância dos grupos com a divisão pública × privada conforme as perguntas usadas**

![Figura 5 – Concordância dos grupos com a divisão pública × privada conforme as perguntas usadas](../../../MultiENADE_Analises/figuras/figura_3_ari_perguntas.png)

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP).

O agrupamento, portanto, reproduz a divisão entre públicas e privadas, mas por um eixo estreito: a forma de pagamento do curso. Os grupos também diferem na avaliação das aulas práticas. A proporção de estudantes que concordam totalmente que os ambientes de aulas práticas são adequados é menor no grupo das públicas (38,7%) do que nos privados (59,4% e 63,9%). Isso não indica que melhor infraestrutura se associe a menor nota. Indica que estudantes de cursos privados avaliam melhor essa infraestrutura, e esses cursos têm, em média, notas menores. A relação passa pela divisão entre os setores.

O silhouette de 0,212 indica grupos pouco separados, e quatro cursos ficam mais próximos de outro grupo do que do seu. Os grupos devem ser lidos como perfis de financiamento, e não como categorias naturais dos cursos.

## 4.4 A regressão confirma e qualifica a divisão

A Tabela 5 e a Figura 6 mostram a escada de modelos. Saber apenas se o curso é público ou privado (modelo 1) explica em média 6% da variação da nota, com grande oscilação entre as divisões (desvio de 0,21). O ganho sobre a média é positivo em 37 das 50 divisões, abaixo do critério de 40, e conta como empate. A categoria descreve uma diferença real de médias (seção 4.2), mas, sozinha, prevê de forma fraca e instável.

**Tabela 5 – Escada de modelos na validação cruzada repetida (alvo: nota centrada por área)**

| Modelo | Variáveis | \(R^2\) médio | Desvio | MAE (pontos) |
|---|---|---:|---:|---:|
| 0 | Nenhuma (média) | −0,08 | 0,12 | 4,92 |
| 1 | Pública (linear) | 0,06 | 0,21 | 4,53 |
| 2 | Pública + componentes econômicos (linear) | 0,31 | 0,15 | 3,86 |
| **3** | **14 variáveis (Random Forest, modelo final)** | **0,49** | **0,14** | **3,38** |
| 3L | 14 variáveis (linear) | 0,36 | 0,26 | 3,52 |
| 4 | 14 variáveis + categoria administrativa (Random Forest) | 0,49 | 0,14 | 3,38 |
| 5 | 14 variáveis sem as substitutas (Random Forest) | 0,34 | 0,15 | 3,80 |

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP). Validação cruzada de cinco partes repetida 10 vezes (50 avaliações). Desvio = desvio-padrão do \(R^2\) entre as 50 avaliações.

**Figura 6 – R² dos modelos da escada nas 50 avaliações da validação cruzada**

![Figura 6 – R² dos modelos da escada nas 50 avaliações da validação cruzada](../../../MultiENADE_Analises/figuras/figura_4_escada_modelos.png)

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP).

Acrescentar o índice de trabalho e renda (modelo 2) eleva o \(R^2\) para 0,31, e o modelo final chega a **0,49 ± 0,14**, com erro médio de 3,4 pontos, cerca de 60% do teto estimado de 0,82 (seção 3.6). Os dois ganhos atendem ao critério (46 de 50 divisões cada um). Três comparações qualificam esse resultado:

- **A categoria administrativa não acrescenta nada ao modelo final** (modelo 4: diferença média de −0,001). As substitutas do tipo de instituição já carregam toda a informação da categoria.
- **O modelo depende das substitutas.** Sem elas (modelo 5), o \(R^2\) cai 0,14 em média (de 0,488 para 0,344; os valores arredondados da Tabela 5 sugerem 0,15), com perda em 45 das 50 divisões.
- **O algoritmo importa menos do que as variáveis.** O modelo linear com as mesmas 14 variáveis (3L) não fica claramente atrás pelo critério adotado: perde em 36 das 50 divisões, abaixo do limite de 40. Mas fica 0,13 abaixo em média e é bem menos estável (desvio de 0,26, contra 0,14), o que é esperado em um modelo linear com variáveis fortemente correlacionadas entre si, como as substitutas (seção 2.3). Com a nota bruta como alvo, a desvantagem do modelo linear atende ao critério.

O \(R^2\) do modelo final foi de 0,49 com a nota centrada, 0,44 com a nota padronizada por área, 0,44 com a formação geral e o componente específico padronizados separadamente e 0,42 com a nota bruta. Com exceção dessa última comparação, todos os vereditos da escada foram iguais nos quatro alvos. O resultado não depende, portanto, de como a nota foi ajustada entre as áreas.

O \(R^2\) de 0,498 da fase exploratória foi obtido em uma única divisão de 33 cursos para teste, com a nota bruta. Repetindo o mesmo procedimento em 100 divisões diferentes (Figura 7), o \(R^2\) médio foi de 0,44, com 90% dos valores entre 0,25 e 0,56. O 0,498 ficou acima de 69% delas: uma divisão favorável, mas não fora do comum. Ajustar a PCA econômica somente com os cursos de treino não alterou o resultado (diferença média de 0,0005).

**Figura 7 – R² do modelo final em 100 divisões treino/teste diferentes**

![Figura 7 – R² do modelo final em 100 divisões treino/teste diferentes](../../../MultiENADE_Analises/figuras/figura_5_r2_100_divisoes.png)

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP).

**Direção dos efeitos.** A Figura 8 resume os valores SHAP calculados nas previsões fora do treino (seção 3.8). As contribuições foram agrupadas nos três blocos do Quadro 4. As substitutas do tipo de instituição respondem por 59% da contribuição total, o índice econômico por 23% e as demais variáveis por 18%. A variável de maior peso é a proporção de estudantes com bolsa de iniciação científica (`QE_I13_B`): entre os cursos do quartil mais alto e os do quartil mais baixo dessa proporção, a contribuição para a nota prevista difere em 4,1 pontos. A proporção sem nenhuma bolsa acadêmica (`QE_I13_A`) atua no sentido oposto (−2,7 pontos). O índice de trabalho e renda vem em seguida, com efeito positivo (+2,7 pontos): cursos cujos estudantes trabalham mais e têm maior renda familiar tendem a ter notas mais altas.

**Figura 8 – Contribuição das variáveis para a nota prevista (SHAP), por bloco e com direção**

![Figura 8 – Contribuição das variáveis para a nota prevista (SHAP), por bloco e com direção](../../../MultiENADE_Analises/figuras/figura_6_shap.png)

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP).

A importância preditiva não indica causalidade (seções 2.6 e 2.8). Esse cuidado é especialmente necessário para a bolsa de iniciação científica, que costuma ser concedida a estudantes de bom desempenho e pode funcionar como marcador do desempenho, e não como sua causa.

**Trabalho e renda.** O efeito positivo do índice de trabalho e renda contraria a expectativa de que trabalhar mais prejudique o desempenho. A análise complementar (Tabela 6) mostra de onde ele vem. Entre as três variáveis do índice, a mais associada à nota é a renda familiar, com correlação de Spearman de 0,46 nos 161 cursos, 0,65 entre os públicos e 0,39 entre os privados. A situação de trabalho tem associação menor, mas também positiva nos dois setores (0,32 e 0,37). A idade média dos estudantes quase não se relaciona com a nota (−0,05 nos 161 cursos), o que afasta a hipótese de que o índice apenas identifique cursos com estudantes mais velhos. A renda familiar média é praticamente igual nos dois setores (1,94 nas públicas e 1,96 nas privadas, na escala de 0 a 6), de modo que o índice não repete a divisão entre eles: ele distingue cursos dentro de cada setor, como se vê a seguir.

**Tabela 6 – Correlação de Spearman das variáveis econômicas com a nota centrada, por curso**

| Variável (média ou proporção do curso) | Todos (161) | Públicas (74) | Privadas (87) |
|---|---:|---:|---:|
| Índice de trabalho e renda (`PCA_ECON_1`) | 0,37 | 0,46 | 0,43 |
| Renda familiar (`QE_I08`, 0 a 6) | 0,46 | 0,65 | 0,39 |
| Situação financeira (`QE_I09`, 0 a 5) | 0,27 | 0,32 | 0,29 |
| Situação de trabalho (`QE_I10`, 0 a 4) | 0,21 | 0,32 | 0,37 |
| Idade média dos estudantes | −0,05 | −0,18 | 0,06 |
| Proporção no turno noturno | −0,31 | −0,28 | 0,19 |

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP).

A relação com a renda é coerente com a literatura: Rezende et al. (2022, p. 167) encontraram notas maiores nas faixas de renda familiar mais altas e associam a renda a melhores condições de estudo. Sobre o trabalho, a literatura não é uniforme. No ENADE 2017, considerando todos os cursos, a nota caía com as horas trabalhadas; entre os estudantes de Sistemas de Informação, porém, em que 56,3% trabalhavam 40 horas semanais ou mais, a correlação entre horas de trabalho e nota foi de cerca de −0,01 (REZENDE et al., 2022, p. 175). Uma hipótese para o sinal positivo em Computação é que parte dos estudantes que trabalham já atue na área, mas o questionário não informa a área do trabalho, e a hipótese não pode ser verificada com estes dados. Como as variáveis são médias por curso, o resultado também não indica que o estudante que trabalha mais tenha nota maior (seção 2.8): indica que cursos cujos estudantes, em média, têm maior renda e trabalham mais tendem a ter notas mais altas.

Esse resultado também qualifica a explicação, apresentada por Rezende et al. (2022, p. 167) a partir da literatura, de que a renda familiar elevada favorece o acesso às instituições públicas. Na amostra, a renda média dos estudantes é praticamente a mesma nos dois setores, e a relação da renda com a nota aparece dentro de cada um deles, e não entre eles. A correlação do índice com a nota é, inclusive, maior dentro de cada setor (0,46 e 0,43) do que nos 161 cursos juntos (0,37): misturar setores com notas médias diferentes e renda semelhante enfraquece a relação. A diferença em relação à literatura pode decorrer do recorte, restrito a cursos de Computação do Norte e do Nordeste, e do nível de análise, já que aqui se comparam médias de cursos, e não estudantes; os dados deste trabalho não permitem distinguir entre essas explicações.

**Turno noturno.** A proporção de estudantes no turno noturno tem correlação negativa com a nota nos 161 cursos (−0,31) e entre os públicos (−0,28), mas positiva entre os privados (0,19) (Tabela 6). O resultado geral é coerente com Rosa et al. (2021, p. 1482), que encontraram desempenho baixo para cerca de 62% dos estudantes do turno noturno de Ciência da Computação no ENADE 2017. A inversão do sinal entre os setores indica, porém, que parte da relação geral vem da composição da amostra: o turno noturno é muito mais comum nos cursos privados (87% dos estudantes, em média) do que nos públicos (22%), e os privados têm notas menores. Como as correlações são calculadas por curso, elas também não indicam que o estudante do turno noturno tenha nota menor (seção 2.8).

**Dentro de cada setor.** Os dois blocos principais atuam em níveis diferentes. Na média de cada grupo do agrupamento, a contribuição das substitutas é de +2,2 pontos no grupo das públicas e de cerca de −3,0 nos dois grupos privados, enquanto a do índice econômico é próxima de zero nos três. As substitutas, portanto, explicam a diferença **entre** os setores, e o índice de trabalho e renda explica diferenças **dentro** deles. A Tabela 7 e a Figura 9 confirmam isso. O modelo final explica 59% da variação da nota entre os cursos públicos e 26% entre os privados. Um modelo que só soubesse o tipo de instituição explicaria zero nos dois casos.

**Tabela 7 – Variação da nota explicada dentro de cada setor (previsões fora do treino)**

| Modelo | Públicas (74 cursos) | Privadas (87 cursos) |
|---|---:|---:|
| 1: só pública (linear) | 0 | 0 |
| 2: pública + componentes econômicos (linear) | 0,36 | 0,09 |
| 3: modelo final (Random Forest) | 0,59 | 0,26 |

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP). Média de 10 repetições da validação cruzada; desvio-padrão entre as repetições de no máximo 0,04 em todos os casos.

**Figura 9 – Variação da nota explicada dentro de cada setor**

![Figura 9 – Variação da nota explicada dentro de cada setor](../../../MultiENADE_Analises/figuras/figura_7_r2_dentro_setor.png)

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP).

Na análise complementar de retirada de uma variável (seção 3.8), retirar apenas `QE_I11_A`, a variável quase idêntica à categoria, não muda o desempenho (\(R^2\) de 0,490, contra 0,488). As outras substitutas compensam a sua ausência. Diferentemente do agrupamento, a regressão não depende de um único item.

**Comparação com a literatura.** O \(R^2\) de 0,49 em validação cruzada é maior que o de 0,321 obtido por Viana Filho e Carvalho (2025) com regressão linear sobre as médias dos cursos de Computação no ENADE 2021. Os números, porém, não são diretamente comparáveis: aquele estudo reuniu cinco grupos de cursos de Computação, usou as médias das respostas ao questionário como variáveis e não descreve separação entre treino e teste, enquanto este usa 161 cursos de duas áreas, um conjunto selecionado de variáveis e mede o desempenho fora do treino. Os fatores encontrados convergem com a literatura: a categoria administrativa e o financiamento das mensalidades (ROSA et al., 2021; REZENDE et al., 2022), a renda familiar (ARAÚJO, 2017; REZENDE et al., 2022) e as oportunidades acadêmicas, como projetos de pesquisa e monitoria (VIANA FILHO; CARVALHO, 2025). O que este trabalho acrescenta é a medida de quanto a categoria explica sozinha e de quanto as demais variáveis explicam dentro de cada setor.

## 4.5 A associação como contraponto

A análise de associação quase não encontra ligação entre a percepção dos estudantes e a faixa de desempenho do curso. Para cada item e nível de resposta, a proporção dentro de cada faixa ficou entre 0,84 e 1,11 vezes a proporção geral (1 indica ausência de associação). O maior desvio é o da resposta máxima sobre oportunidades de iniciação científica, menos frequente na faixa baixa (0,84) e mais frequente na alta (1,11).

As 50 regras publicadas são dominadas por um efeito halo (seção 2.8): estudantes que avaliam bem um aspecto do curso tendem a avaliar bem os demais. Nenhuma delas tem a faixa de desempenho na conclusão. Isso, porém, é efeito do filtro de publicação, e não ausência de regras. Entre as 377 regras com até três itens, dez têm "desempenho alto" na conclusão, com confiança entre 0,50 e 0,58 e lift entre 1,20 e 1,41. Todas ficam fora das 50 publicadas porque o menor lift publicado é 1,90. Seis dessas dez envolvem a resposta máxima sobre oportunidades de iniciação científica, o mesmo padrão das regras que se repetiram nas duas metades da base (seção 3.7).

Quatro regras publicadas têm "desempenho baixo" na condição, como `desempenho_baixo` + `metodologia_inovadora_5` → `formacao_critica_5` (confiança de 0,54 e lift de 2,13). A Tabela 8 mostra que essas regras dizem respeito à relação entre os itens, e não ao desempenho. Sem a faixa, as mesmas relações têm lift de cerca de 1,8 e confiança entre 0,47 e 0,54. Nas três faixas, a confiança é parecida; a faixa baixa apenas a eleva um pouco acima do corte de 0,50, e por isso a regra aparece com ela.

**Tabela 8 – Confiança das regras publicadas com desempenho na condição, por faixa**

| Regra (sem a faixa) | Lift sem a faixa | Confiança: baixo | Confiança: médio | Confiança: alto |
|---|---:|---:|---:|---:|
| metodologia inovadora 5 → formação crítica 5 | 1,84 | 0,54 | 0,45 | 0,43 |
| oportunidades de IC 5 → disponibilidade dos professores 5 | 1,80 | 0,52 | 0,46 | 0,44 |
| disponibilidade dos professores 5 → domínio dos professores 5 | 1,82 | 0,58 | 0,55 | 0,50 |
| domínio dos professores 5 → disponibilidade dos professores 5 | 1,82 | 0,51 | 0,47 | 0,46 |

Fonte: elaborado pelo autor a partir dos microdados do ENADE 2021 (INEP). IC = iniciação científica.

No nível do curso, o resultado é o mesmo. A correlação de Spearman entre a proporção de estudantes que concordam com cada item (respostas 5 ou 6) e a nota centrada fica entre 0,005 e 0,117 para cinco dos seis itens. A exceção é o item de oportunidades de iniciação científica (0,315).

A análise de respostas repetidas (seção 3.8) indica um fator que enfraquece essa análise: 24,8% dos estudantes deram a mesma resposta aos seis itens, e em 82,3% desses casos foi a resposta máxima. Esse padrão de não diferenciação (seção 2.8) é menos frequente na faixa alta (19,7%) do que nas outras duas (cerca de 28%), o que sugere que parte das percepções positivas reflete uma avaliação geral do curso, e não de cada aspecto.

A associação funciona, assim, como contraponto: a percepção do curso pelos estudantes quase não se liga ao desempenho. O único sinal consistente, embora fraco, é o da iniciação científica, que converge com a variável de maior peso na regressão (`QE_I13_B`). Recalcular as faixas dentro de cada área com a nota centrada (seção 3.7) mudou a faixa de 30 dos 169 cursos, mas as regras publicadas que envolvem desempenho permaneceram as mesmas; por isso, a versão de produção, com a nota bruta, foi mantida.

## 4.6 O que convergiu e o que não convergiu

O Quadro 5 resume o que cada técnica mostrou e a sua relação com a divisão entre instituições públicas e privadas.

**Quadro 5 – Síntese da verificação entre as técnicas**

| Técnica | O que recebeu | O que mostrou | Relação com público × privado |
|---|---|---|---|
| Agrupamento | Proporções de financiamento, ação afirmativa e avaliação das aulas práticas, por curso | Três perfis de financiamento | Reproduz a divisão (ARI 0,855), mas só pela pergunta de financiamento; sem ela, a divisão some (0,142) |
| Regressão | 14 variáveis socioeconômicas, acadêmicas e institucionais, por curso | \(R^2\) de 0,49 ± 0,14; maiores pesos: bolsa de iniciação científica e índice de trabalho e renda | Confirma, porque as substitutas da categoria têm o maior peso e a categoria não acrescenta nada a elas. Qualifica, porque a categoria sozinha prevê mal (0,06) e o modelo explica 59% da variação dentro das públicas e 26% dentro das privadas |
| Associação | Seis itens de percepção, por estudante, com a faixa de desempenho do curso | Efeito halo entre percepções; vínculo fraco com o desempenho | Não se relaciona diretamente; o único sinal (iniciação científica) converge com a regressão |

Fonte: elaborado pelo autor.

Como prevê a triangulação (seção 2.2), a integração das técnicas teve um papel que nenhuma delas cumpriria sozinha. Isolado, o agrupamento levaria a uma conclusão quase óbvia: os cursos se dividem em públicos e privados. A regressão mostrou que essa divisão, embora real, explica pouco da nota por si só. O que explica a nota são dois fatores que atuam em níveis diferentes: o acesso à pesquisa e às bolsas acadêmicas, cujo peso acompanha a divisão entre os setores, e a situação de trabalho e renda dos estudantes, que não difere entre eles e distingue os cursos dentro de cada setor, onde o agrupamento não enxerga diferenças. A associação mostrou que a percepção do curso pelos estudantes é uma dimensão quase independente do desempenho, mas apontou para o mesmo fator, a iniciação científica, que a regressão destacou. Por fim, o teste sem a pergunta de financiamento só foi possível porque havia mais de uma técnica para comparar, e ele revelou que a separação dos grupos depende de um único item do questionário.

---

# 5 CONSIDERAÇÕES FINAIS

Este trabalho apresentou o MultiENADE, um artefato computacional para análise multidimensional de microdados do ENADE, e o utilizou para responder a uma pergunta: os padrões encontrados por agrupamento, regressão e regras de associação convergem para a divisão entre instituições públicas e privadas, e o que eles mostram além dela?

O objetivo geral foi cumprido: o processo foi desenvolvido, está em funcionamento no painel do EnadeX e foi usado para responder ao problema. Quanto aos objetivos específicos, (a) a preparação e a integração dos dados alimentam os três modelos e o painel (seção 4.1); (b) o agrupamento identificou três perfis de financiamento (seção 4.3); (c) a regressão identificou a bolsa de iniciação científica e o índice de trabalho e renda como os fatores de maior peso (seção 4.4); (d) as regras de associação mostraram que as percepções dos estudantes quase não se associam ao desempenho (seção 4.5); e (e) a comparação entre as técnicas e com a análise por tipo de instituição está sintetizada na seção 4.6.

A resposta tem três partes. O agrupamento reproduz a divisão: os três perfis formados sem a nota e sem a categoria administrativa coincidem quase totalmente com ela (ARI de 0,855). Mas a separação vem de uma única pergunta, a de financiamento das mensalidades, e desaparece sem ela. A regressão confirma e qualifica a divisão. As variáveis mais ligadas ao tipo de instituição têm o maior peso, e a categoria administrativa não acrescenta nada a elas. Porém, saber apenas se o curso é público ou privado explica 6% da variação da nota, enquanto o modelo com 14 variáveis explica 49% (± 14%). Esse modelo explica 59% da variação entre os cursos públicos e 26% entre os privados. Os fatores de maior peso são a proporção de estudantes com bolsa de iniciação científica e o índice de trabalho e renda, cuja associação com a nota vem principalmente da renda familiar. A associação funciona como contraponto: a percepção dos estudantes sobre o curso quase não se liga ao desempenho, e o único sinal encontrado, também fraco, aponta para a iniciação científica. Em todas as partes, a diferença entre os setores é uma média que varia com a área: 7,8 pontos em Ciência da Computação e 2,8 em Sistemas de Informação (seção 4.2).

A principal contribuição do trabalho é esse resultado de verificação. A divisão entre públicas e privadas é real, mas estreita. Ela resume, sobretudo, diferenças de acesso à pesquisa e às bolsas acadêmicas. A situação de trabalho e renda dos estudantes, que é praticamente a mesma nas públicas e nas privadas, não faz parte dessa divisão, mas distingue os cursos dentro de cada setor: o modelo explica 59% da variação entre os cursos públicos e 26% entre os privados. Foi a comparação entre as técnicas, e entre elas e a análise por tipo de instituição, que tornou isso visível.

Para coordenadores de curso e gestores institucionais, o resultado sugere olhar, além do setor a que o curso pertence, para fatores sobre os quais a instituição pode agir. A oferta de iniciação científica e de bolsas acadêmicas está entre as variáveis de maior peso, e cursos com mais estudantes nessas atividades tendem a ter notas mais altas. Os dados não permitem afirmar que ampliar essa oferta elevaria o desempenho, porque a bolsa de iniciação científica também pode ser consequência do bom desempenho; mas indicam onde vale investigar, por exemplo comparando cursos semelhantes do mesmo setor que ofereçam essas oportunidades em proporções diferentes. Para as políticas de financiamento estudantil, o agrupamento indica que o FIES e o ProUni distinguem perfis de cursos privados, embora o grupo do ProUni parcial tenha apenas oito cursos e os grupos sejam pouco separados (seção 4.3). Para a regulação, a categoria administrativa, sozinha, descreve mal o desempenho de um curso: dois cursos do mesmo setor podem estar muito distantes entre si.

A segunda contribuição é o próprio artefato. O MultiENADE reúne preparação de dados, três técnicas de modelagem e mecanismos de interpretação em um processo reproduzível, organizado em camadas e com resultados publicados em uma API e no painel do EnadeX e código em repositórios públicos (seções 3.2 e 4.1). As análises de verificação foram implementadas em scripts que conferem se reproduzem os números do sistema antes de qualquer medida, e os critérios de cada teste foram definidos antes dos resultados.

A terceira contribuição é a documentação da fase exploratória e da sua verificação. Ela mostrou que a escolha das variáveis pesou mais do que a do algoritmo ou dos hiperparâmetros, que manter a nota fora das variáveis de agrupamento evita uma circularidade, e que a forma de medir o desempenho do modelo altera o número apresentado: o \(R^2\) de 0,498 obtido em uma única divisão de teste ficou acima de 69% das divisões possíveis.

Considerando a perspectiva de Design Science Research, a avaliação realizada foi computacional e empírica, pelos métodos experimental e descritivo. Não foram realizados testes com especialistas ou usuários, estudos formais de usabilidade nem teste em campo, no ambiente de aplicação, como recomenda Hevner (2007). Araújo (2020), por exemplo, avaliou a sua ferramenta com professores, estudantes e coordenadores, etapa que este trabalho não cumpriu.

Entre as limitações, reunidas como ameaças à validade na seção 3.10, destacam-se:

- **as duas fases usaram os mesmos 161 cursos**, e as medidas de desempenho são, por isso, estimativas otimistas; a verificação atesta a consistência dos resultados, e não a sua generalização;
- **a variável de financiamento** (`QE_I11_A`) é quase idêntica ao indicador de instituição pública (correlação de 0,986), e a separação dos grupos depende dela;
- **a escolha das perguntas do agrupamento** considerou a diferença de nota entre os grupos, e os grupos formados são pouco separados (silhouette de 0,212);
- **os limiares de decisão são convenções** deste trabalho, fixadas antes da execução, e não testes de significância;
- **foram excluídos os cursos com menos de cinco estudantes com nota válida e os 14,5% de inscritos sem questionário**, o que pode reduzir a representatividade dos cursos pequenos;
- **o alvo reúne duas provas diferentes**, de Ciência da Computação e de Sistemas de Informação; o ajuste pela média nacional da área reduz, mas não elimina, essa diferença, e os resultados foram confirmados com três alvos alternativos;
- **as conclusões valem no nível do curso**, e não do estudante, porque os arquivos dos microdados não permitem vincular as respostas de um mesmo estudante; atribuí-las aos estudantes seria incorrer na falácia ecológica;
- **a amostra tem 161 cursos**, o que se reflete na oscilação do \(R^2\) entre as divisões da validação (desvio de 0,14);
- **as relações observadas não são causais**, em especial a da bolsa de iniciação científica, que pode ser consequência do bom desempenho, e a do índice de trabalho e renda, cuja explicação não pode ser verificada com estes dados;
- **um quarto dos estudantes deu a mesma resposta aos seis itens de percepção**, o que enfraquece a análise de associação;
- **o recorte segue o ambiente de aplicação**: os resultados valem para cursos de Ciência da Computação e de Sistemas de Informação do Norte e do Nordeste na edição de 2021, aplicada durante a pandemia, e não devem ser generalizados para outras regiões, áreas ou edições sem nova análise; a ausência de teste formal de significância das regras de associação, cujas metades de validação compartilham cursos, também deve ser considerada.

Como trabalhos futuros, recomenda-se:

- ampliar o estudo para outras edições do ENADE, com harmonização das variáveis entre os anos, e para outras regiões;
- aplicar o modelo já ajustado a outra edição do ENADE, para medir o seu desempenho em cursos que não participaram da sua construção;
- refazer o agrupamento dentro das instituições públicas e dentro das privadas, para identificar perfis que a divisão entre os setores encobre;
- repetir a análise de associação no nível do curso, com o desempenho na conclusão das regras;
- avaliar o artefato com coordenadores, gestores e especialistas no ambiente de aplicação e integrá-lo aos demais componentes do EnadeX, de explicabilidade, segmentação visual e análise temporal.

Em síntese, a integração de técnicas mostrou que a divisão entre instituições públicas e privadas, visível no agrupamento, encobre diferenças dentro de cada setor que a regressão revela, e que a associação, por um caminho independente, confirma ao apontar o mesmo fator, a iniciação científica. O MultiENADE demonstra, assim, que a análise multidimensional serve não apenas para produzir visões diferentes dos dados, mas para verificar e qualificar um achado, mantendo a distinção entre associação, capacidade preditiva e causalidade.

---

# REFERÊNCIAS

AAS, Kjersti; JULLUM, Martin; LØLAND, Anders. Explaining individual predictions when features are dependent: more accurate approximations to Shapley values. **Artificial Intelligence**, v. 298, art. 103502, 2021. DOI: 10.1016/j.artint.2021.103502.

AGRAWAL, Rakesh; SRIKANT, Ramakrishnan. Fast algorithms for mining association rules. In: **Proceedings of the 20th International Conference on Very Large Data Bases (VLDB)**. Santiago de Chile: Morgan Kaufmann, 1994. p. 487-499.

ARAÚJO, Fatima Helena Ramos de. **Determinantes do desempenho dos alunos das instituições de ensino superior brasileiras no ENADE 2013**. 2017. 60 f. Dissertação (Mestrado Profissional em Economia do Setor Público) — Universidade Federal do Ceará, Fortaleza, 2017.

ARAÚJO, Rodrigo Alexandrino. **Análise dos microdados do Enade: proposta de uma ferramenta de exploração utilizando mineração de dados**. 2020. 69 f. Dissertação (Mestrado em Ciência da Computação) — Universidade Federal de Goiás, Goiânia, 2020.

BAKER, Ryan Shaun Joazeiro de; ISOTANI, Seiji; CARVALHO, Adriana Maria Joazeiro Baker de. Mineração de Dados Educacionais: oportunidades para o Brasil. **Revista Brasileira de Informática na Educação**, v. 19, n. 2, p. 3-13, 2011.

BERVIAN, Luciana Merlin; CORRÊA, Marianna. ENADE: impactos da categoria administrativa, organização acadêmica e número de participantes no desempenho dos estudantes. **Revista de Administração Educacional**, Recife, v. 1, n. 2, p. 6-27, jul./dez. 2015.

BRASIL. **Lei nº 10.861, de 14 de abril de 2004**. Institui o Sistema Nacional de Avaliação da Educação Superior (SINAES) e dá outras providências. Brasília, DF: Presidência da República, 2004. Disponível em: https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2004/lei/l10.861.htm. Acesso em: 2 dez. 2026.

BRASIL. **Lei nº 13.709, de 14 de agosto de 2018**. Lei Geral de Proteção de Dados Pessoais (LGPD). Brasília, DF: Presidência da República, 2018. Disponível em: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm. Acesso em: 3 dez. 2026.

BREIMAN, Leo. Random forests. **Machine Learning**, v. 45, n. 1, p. 5-32, 2001. DOI: 10.1023/A:1010933404324.

BRIN, Sergey; MOTWANI, Rajeev; ULLMAN, Jeffrey D.; TSUR, Shalom. Dynamic itemset counting and implication rules for market basket data. **ACM SIGMOD Record**, v. 26, n. 2, p. 255-264, 1997. DOI: 10.1145/253262.253325.

CRISPIM NETO, Wilton Ribeiro. **O uso de mineração de dados educacionais sob o ENADE como apoio ao processo de tomada de decisão de gestores do ensino superior**. 2021. 57 f. Trabalho de Conclusão de Curso (Graduação em Engenharia de Software) — Universidade Federal do Ceará, Campus de Quixadá, Quixadá, 2021.

FAYYAD, Usama; PIATETSKY-SHAPIRO, Gregory; SMYTH, Padhraic. From data mining to knowledge discovery in databases. **AI Magazine**, v. 17, n. 3, p. 37-54, 1996.

GUILHEN, Bruno Anselmo. **Avaliação de algoritmos para a análise preditiva das notas de Engenharia no ENADE utilizando dados socioeconômicos**. 2024. 82 p. Dissertação (Mestrado em Ciências) — Escola Politécnica, Universidade de São Paulo, São Paulo, 2024. DOI: 10.11606/D.3.2024.tde-28052024-082941.

HEVNER, Alan R. A three cycle view of design science research. **Scandinavian Journal of Information Systems**, v. 19, n. 2, p. 87-92, 2007.

HEVNER, Alan R. et al. Design science in information systems research. **MIS Quarterly**, v. 28, n. 1, p. 75-105, 2004.

HUBERT, Lawrence; ARABIE, Phipps. Comparing partitions. **Journal of Classification**, v. 2, n. 1, p. 193-218, 1985. DOI: 10.1007/BF01908075.

INSTITUTO NACIONAL DE ESTUDOS E PESQUISAS EDUCACIONAIS ANÍSIO TEIXEIRA (INEP). **Microdados do Enade 2021**. Brasília, DF: Inep, 2022a. Disponível em: https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enade. Acesso em: 13 set. 2026.

INSTITUTO NACIONAL DE ESTUDOS E PESQUISAS EDUCACIONAIS ANÍSIO TEIXEIRA (INEP). **Relatório síntese de área**: Ciência da Computação (bacharelado/licenciatura): Enade 2021. Brasília, DF: Inep, 2022b. Disponível em: https://download.inep.gov.br/educacao_superior/enade/relatorio_sintese/2021/Enade_2021_Relatorios_Sintese_Area_Ciencia_Computacao.pdf. Acesso em: 22 nov. 2026.

JAMES, Gareth; WITTEN, Daniela; HASTIE, Trevor; TIBSHIRANI, Robert. **An introduction to statistical learning**: with applications in R. New York: Springer, 2013.

JICK, Todd D. Mixing qualitative and quantitative methods: triangulation in action. **Administrative Science Quarterly**, v. 24, n. 4, p. 602-611, 1979. DOI: 10.2307/2392366.

JOLLIFFE, Ian T.; CADIMA, Jorge. Principal component analysis: a review and recent developments. **Philosophical Transactions of the Royal Society A**, v. 374, n. 2065, art. 20150202, 2016. DOI: 10.1098/rsta.2015.0202.

KAUFMAN, Shachar; ROSSET, Saharon; PERLICH, Claudia; STITELMAN, Ori. Leakage in data mining: formulation, detection, and avoidance. **ACM Transactions on Knowledge Discovery from Data**, v. 6, n. 4, p. 1-21, 2012. DOI: 10.1145/2382577.2382579.

KROSNICK, Jon A. Response strategies for coping with the cognitive demands of attitude measures in surveys. **Applied Cognitive Psychology**, v. 5, n. 3, p. 213-236, 1991. DOI: 10.1002/acp.2350050305.

LIMA, Priscila da Silva Neves et al. Análise de dados do Enade e Enem: uma revisão sistemática da literatura. **Avaliação: Revista da Avaliação da Educação Superior**, v. 24, n. 1, p. 89-107, 2019.

LUNDBERG, Scott M.; LEE, Su-In. A unified approach to interpreting model predictions. In: GUYON, I. et al. (ed.). **Advances in Neural Information Processing Systems 30**. [S. l.]: Curran Associates, 2017. Disponível em: https://proceedings.neurips.cc/paper_files/paper/2017/file/8a20a8621978632d76c43dfd28b67767-Paper.pdf. Acesso em: 3 dez. 2026.

MACQUEEN, James. Some methods for classification and analysis of multivariate observations. In: **Proceedings of the Fifth Berkeley Symposium on Mathematical Statistics and Probability**. Berkeley: University of California Press, 1967. v. 1, p. 281-297.

PEFFERS, Ken et al. A design science research methodology for information systems research. **Journal of Management Information Systems**, v. 24, n. 3, p. 45-77, 2007.

REZENDE, Caio Cézar da Silva; CANTARINO, Luiz Antonio Borges; SOUZA, Phillipe Ferreira de; ALVES, Tatiane Ornelas Martins; CAMPOS, Ricardo Silva. O impacto de aspectos socioeconômicos no desempenho de estudantes de Sistemas de Informação no Enade. **Revista Brasileira de Informática na Educação**, v. 30, p. 157-181, 2022. DOI: 10.5753/rbie.2022.2093.

ROBINSON, W. S. Ecological correlations and the behavior of individuals. **American Sociological Review**, v. 15, n. 3, p. 351-357, 1950. DOI: 10.2307/2087176.

ROSA, Eliene Ribeiro; FERREIRA, Deller James; SILVA, Nádia Félix Felipe da; ASSIS, Alfredo. Estudo exploratório através de análises longitudinais aplicado à Ciência da Computação a partir da base de dados do ENADE. **Revista Brasileira de Informática na Educação**, v. 29, p. 1463-1486, 2021. DOI: 10.5753/rbie.2021.2073.

ROUSSEEUW, Peter J. Silhouettes: a graphical aid to the interpretation and validation of cluster analysis. **Journal of Computational and Applied Mathematics**, v. 20, p. 53-65, 1987. DOI: 10.1016/0377-0427(87)90125-7.

SPEARMAN, C. The proof and measurement of association between two things. **The American Journal of Psychology**, v. 15, n. 1, p. 72-101, 1904. DOI: 10.2307/1412159.

THORNDIKE, E. L. A constant error in psychological ratings. **Journal of Applied Psychology**, v. 4, n. 1, p. 25-29, 1920. DOI: 10.1037/h0071663.

VIANA FILHO, Ricardo Ullysses Macedo; CARVALHO, Marcus Williams Aquino de. Análise dos microdados do Enade e sua relação com a nota do Enade para os cursos de Computação. In: WORKSHOP SOBRE EDUCAÇÃO EM COMPUTAÇÃO (WEI), 33., 2025. **Anais** [...]. Porto Alegre: Sociedade Brasileira de Computação, 2025. p. 1324-1334. DOI: 10.5753/wei.2025.9291.

<!-- PENDENTE (2026-12-03): HUBERT; ARABIE (1985), ROUSSEEUW (1987), BREIMAN (2001) e JOLLIFFE; CADIMA (2016) conferidos no Crossref (DOI, volume, número e páginas). JICK (1979): Crossref confirma volume, número e página inicial (602); a página final (611) não foi conferida. MACQUEEN (1967): sem DOI, não conferido. LUNDBERG; LEE (2017): conferido no BibTeX oficial da NeurIPS (sem paginação). GUILHEN (2024): conferido na folha de rosto e na ficha catalográfica do PDF da USP. -->
<!-- PENDENTE (2026-12-02): BRIN et al. (1997) conferido no Crossref (metadados e resumo) e pela documentação do mlxtend, que o cita como origem do lift; o texto completo não foi lido (ACM bloqueou o acesso automático). BRASIL (2004): artigos 1º e 5º conferidos no texto da lei; a URL e a ementa não puderam ser reabertas daqui. SPEARMAN (1904): páginas 72-101 conferidas por citação secundária; o conteúdo (correlação por postos e atenuação) foi conferido em cópia do archive.org. INEP (2022b): ano conforme metadados do PDF. -->

---

# APÊNDICE – PROMPTS DE USO DE IA

**Ferramenta utilizada:** Gemini (Google), usado pelo navegador; Claude Code (Anthropic), com os modelos Claude Opus 5.5, Claude Sonnet e Claude Fable.

**Finalidade de utilização:** as ferramentas foram organizadas em uma arquitetura de agentes, usada apenas no subprojeto MultiENADE, com um papel para cada modelo:

- Gemini: agente de pesquisa, usado para levantamento de bibliografia e leitura de artigos e documentos. Ele não faz parte da arquitetura de software do Claude Code: as consultas foram feitas pelo navegador, e o autor trazia os resultados para o projeto. Foi escolhido para essa função por estar integrado ao mecanismo de busca do Google, o que torna a localização e a consulta de fontes mais eficientes.
- Claude Opus 5.5: gestor do projeto. Interagia com o autor, planejava as etapas, os testes e os critérios de análise, organizava os diretórios e criava subagentes para executar as tarefas. A divisão entre gestor e executores foi adotada para economizar tokens: o modelo de maior custo planeja e coordena, e a execução, que consome a maior parte dos tokens, fica com modelos menores.
- Claude Sonnet: subagentes executores, criados pelo gestor para aplicar as alterações de código e de texto. Por serem modelos menores e de menor custo, assumiam o trabalho de execução.
- Claude Fable: subagente revisor, acionado periodicamente pelo gestor para revisar por completo o código, o artigo e a documentação do MultiENADE. Por ser o modelo de maior custo e maior capacidade entre os usados, atuava de forma isolada e pontual: não corrigia erros nem escrevia código, apenas avaliava o conjunto e verificava se as partes do projeto estavam coerentes entre si.

**Prompts ou instruções fornecidas:** O autor dava as instruções ao agente gestor, que as transformava em tarefas para os subagentes. Exemplos de instruções do autor, transcritas como foram escritas:

- "Me explica melhor isso do 1-0"
- "Pode seguir, se for fazer coisas que consomem muita ram, confere se tem disponibilidade"
- "Confere também mais uma coisa, um outro critério era que todas as variáveis do Enade precisavam ser explicadas na primeira vez que ela apareceu no projeto."
- "Tá, então como já está tudo planejado, atualiza logo o back-end, já pode fazer o push, primeiro confere se tem algum pull, alguma alteração externa pendente"

As instruções aos subagentes executores e revisores eram escritas pelo próprio agente gestor, a partir do plano aprovado pelo autor.

**Revisão e edição:** todo o conteúdo produzido pelas ferramentas foi revisado pelo autor. As decisões de método e de argumento, como a tese do artigo, os critérios de análise, a escolha do R² principal e os nomes dos grupos, foram tomadas pelo autor a partir de propostas do agente gestor, e os critérios de análise foram fixados antes de os resultados serem conhecidos. Os números do artigo vêm de scripts versionados, que conferem se reproduzem os resultados do sistema antes de qualquer medida. Alterações com efeito em produção, como a regravação do banco de dados e a publicação do site, só foram feitas com autorização do autor.

**Limitações e considerações éticas:** modelos de linguagem podem gerar informações incorretas, inclusive números e referências. Durante o trabalho, as conferências encontraram erros desse tipo em rascunhos, que foram corrigidos antes de entrar no texto. Por isso, nenhum número foi aceito sem o script que o produz, e as referências sugeridas foram conferidas nas fontes originais. As considerações éticas sobre os dados analisados estão na seção 3.3. A responsabilidade pelo conteúdo, pelas análises e pelas conclusões é do autor.
