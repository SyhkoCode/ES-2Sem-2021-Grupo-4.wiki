O utilizador ao abrir a aplicação depara-se com menu em baixo ilustrado, onde poderá então indicar o projeto Java e onde pretende guardar o ficheiro Excel com as métricas extraídas gerado, de acordo com o ponto 1 das funcionalidades implementadas. Além disso, consegue também visualizar imediatamente o Excel gerado no próprio submenu onde se encontra e o resumo das características no submenu Resumo, cumprindo o ponto 2 das funcionalidades implementadas.

<img src="https://i.imgur.com/mAzfe6z.png" width="591.6" height="415.8"> <img src="https://i.imgur.com/JLBJTd6.png" width="591.6" height="415.8">

<br>
<br>

No menu _Regras_, o utilizador tem acesso a todas as utilidades que um Editor de Regras (como mencionado no ponto 3) oferece. Pode criar regras para cada code smell (**LongMethod** e **GodClass**), tendo a possibilidade de completa personalização: acrescentar múltiplas condições para métrica à escolha dentro dos parâmetros dos code smells, usando operadores lógicos e aritméticos à escolha e definir os limites.  Ao clicar no _icon da Disquete_ pode guardar as regras que criou em simultâneo de ambos os code smells num ficheiro .txt (como indicado no ponto 4). Ao clicar no _icon da Pasta_ pode importar o ficheiro .txt das regras. O _icon do Lixo_ serve para limpar as regras do code smell onde o utilizador se encontra, caso pretenda começar de novo.

<img src="https://i.imgur.com/qksFEIv.png" width="591.6" height="415.8"> 
<br>
<br>
<br>
<br>

No menu _Correr Regras_, o utilizador tem a possibilidade de detetar code smells de acordo com as regras indicadas. Para tal, o utilizador deve indicar o ficheiro Excel com as métricas extraídas gerado no ponto 1 e o ficheiro .txt das regras gerado no ponto 4. Tem a escolha de guardar ou não os resultados da deteção de code smells. De qualquer forma, irá visualizá-los imediamente no próprio menu onde se encontra por **classes** e **métodos** (conforme o ponto 5). Se decidir guardar estes resultados, será gerado o respetivo Ficheiro Excel da Deteção dos Code Smells, com as colunas dos code smells preenchidas de acordo, e guardado na localização escolhida pelo utilizador.

<img src="https://i.imgur.com/oDR3mvg.png" width="591.6" height="415.8"> 
<br>
<br>
<br>
<br>

No menu _Avaliar Regras_, o utilizador poderá então avaliar a qualidade da deteção dos code smells para a sua regra escolhida, cumprindo o ponto 6 das funcionalidades implementadas. Para tal, tem duas possibilidades: pode fazê-lo usando dois ou três ficheiros específicos. Na primeira, o utilizador deve indicar o ficheiro Excel Teórico e o ficheiro Excel gerado no menu _Correr Regras_ que já contém os resultados da deteção de code smells. Na segunda, o utilizador deve indicar o Ficheiro Excel Teórico, o Ficheiro Excel com as métricas extraídas gerado no ponto 1 e o ficheiro .txt das regras. Após clicar em _Avaliar_ verá então, de forma textual e em diagramas pieChart, os resultantes indicadores de acerto e de erro.

<img align="center" src="https://i.imgur.com/V8ECVXG.png" width="591.6" height="415.8">

<br>
<br>

#### <ins>AVISO: O utilizador não deve ter os ficheiros Excel indicados abertos noutra aplicação durante o processo de _correr_ e _avaliar regras_.</ins>



***

### Exemplos Ilustrativos de ficheiros usados e/ou gerados

* **Ficheiro Excel Teórico** é um ficheiro Excel que deve conter, pelo menos, os campos package (correspondente à identificação do package onde se encontra o método), class (correspondente à identificação da classe onde se encontra o método), method (correspondente ao nome do método), e os respetivos campos dos code smells preenchidos. Portanto, pode por exemplo ser um ficheiro Excel com as métricas extraídas gerado no ponto 1 ao qual o utilizador tenha manualmente acrescentado as colunas dos code smells preenchidas com booleans ou um ficheiro que já tenha obtido ao guardar os resultados da deteção dos code smells baseada nas regras indicadas no menu _Correr Regras_ (Ficheiro Excel da Deteção dos Code Smells).

<img src="https://i.imgur.com/ezfJL91.png" width="591.6" height="415.8"> 

<br>
<br>
<br>

* **Ficheiro Excel das Métricas** é o ficheiro Excel gerado (no ponto 1) a partir da extração das métricas sob o projeto Java indicado pelo utilizador.
 
<img src="https://i.imgur.com/z6ePaGj.png" width="591.6" height="415.8"> 

<br>
<br>
<br>

* **Ficheiro Excel da Deteção dos Code Smells** é o ficheiro Excel gerado no menu _Correr Regras_ caso o utilizador escolha _Guardar Code Smells_.
 
<img src="https://i.imgur.com/xp5Dcc4.png" width="591.6" height="415.8"> 

<br>
<br>
<br>

* **Ficheiro .txt das Regras** é o ficheiro .txt gerado quando o utilizador guarda as regras criadas no menu _Regras_.
 
<img src="https://i.imgur.com/gplgjdP.png"> 

<br>