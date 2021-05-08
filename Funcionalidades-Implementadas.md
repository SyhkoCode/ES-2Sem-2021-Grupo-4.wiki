##  [Funcionalidades Implementadas](#funcionalidades)
### 1) _Extração das métricas de código_.
Através da GUI, o utilizador pode indicar a pasta de um projeto Java e é gerado um ficheiro Excel com as métricas extraídas do código do respetivo projeto Java. O nome deste ficheiro Excel gerado é igual ao nome da pasta, indicada pelo utilizador, acrescentando o sufixo “_metrics”.

### 2) _Importação e visualização das métricas_.
Além de ser gerado o ficheiro Excel no ponto 1, o utilizador poderá visualizar imediatamente na GUI o mesmo, bem como um resumo das características gerais do respetivo projeto Java. Estas características gerais incluem o número total de packages, número total de classes, número total de métodos e o  número total de linhas de código do projeto.

### 3) _Editor de Regras para deteção de code smells_.
Através da GUI, o utilizador também pode:
* **definir regras e limites (thresholds) para deteção de code smells**, isto é, escolher as métricas a
serem usadas na regra (entre as métricas identificadas no ficheiro Excel do ponto 1), os thresholds das métricas e os operadores lógicos (AND ou OR) que pretende usar para formar expressões lógicas com as métricas.
* **modificar as regras definidas**, nomeadamente os valores limites (thresholds) para as métricas
envolvidas na deteção dos code smells. Esses limites podem ser configurados como parâmetros das
regras, criando assim a possibilidade de as equipas de desenvolvimento de software definirem as
suas próprias regras de deteção de code smells. A aplicação deverá no mínimo suportar a deteção
dos code smells Long Method e God Class.

### 4) _Guardar as regras definidas pelo utilizador de forma persistente_.
As regras são guardadas em suporte não volátil (disco rígido) para reutilização futura.



### 5) _Deteção de code smells_.
A aplicação identifica a existência (ou não) dos code smells Long Method e God Class, para cada
método e classe presente no projeto Java. Assim, a deteção de code smells é baseada nas regras e
thresholds definidos no ponto 3, utilizando as métricas extraídas do código (NOM_class, LOC_class,
WMC_class, LOC_method, CYCLO_method). Os resultados da deteção de code smells são apresentados na GUI,
organizados da seguinte forma: 1) para as classes, indicação do nome da classe e da presença ou não
do(s) code smell(s); 2) para os métodos, indicação do MethodID e da presença ou não do(s) code
smell(s).

### 6) _Avaliação da qualidade de deteção de code smells_.
A aplicação permite visualizar a qualidade da classificação resultante da aplicação de uma regra
escolhida pelo utilizador. São apresentados na GUI, de forma textual e gráfica:
*  os indicadores de acerto: 
* * code smells corretamente identificados ou verdadeiros positivos – VP
* * ausências de code smells corretamente identificadas ou verdadeiros negativos – VN 
* os indicadores de erro:
* * code smells incorretamente identificados ou falsos positivos – FP 
* * ausências de code smells incorretamente identificadas ou falsos negativos - FN 