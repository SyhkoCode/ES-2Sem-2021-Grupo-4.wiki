Para instalar a aplicação, o utilizador pode fazer uma das seguintes maneiras:
*  Simplesmente clicar no CodeQualityAssessor.jar apresentado. 

*  Correr na linha de comandos: `java -jar CodeQualityAssessor.jar`. 

*  Construir a imagem do Dockerfile apresentado: `docker build -t codequalityassessor .` 
 Criar o respetivo container: ` docker run --name cqaContainer -d -it -e DISPLAY=$USERIP codequalityassessor`
(onde poderá testar o CodeQualityAssessor.jar num ambiente controlado assegurado pelo Docker, fazendo partido de um X11 display server, como por exemplo o [XLauncher](https://sourceforge.net/projects/vcxsrv/) ou [Xming](https://sourceforge.net/projects/xming/)).