# CodeQualityAssessor

![Logo](https://i.imgur.com/QGYPSGx.png)
1. [O que é o CodeQualityAssessor e para que serve?](#what)
2. [O que são Code Smells?](#smells)
3. [Que métricas são usadas?](#metricas)

##  [O que é o CodeQualityAssessor e para que serve?](#what)
A aplicação **CodeQualityAssessor** tem como objetivo auxiliar as equipas de desenvolvimento de software na
**deteção de defeitos de código**. Estes defeitos de código não são bugs (pois não impedem a execução do software),
mas sim representam violações das boas práticas na implementação do software e dificultam a manutenção e
evolução do software por parte das equipas de desenvolvimento.

##  [O que são Code Smells?](#smells)
Estes defeitos são designados na área de engenharia de software por _code smells_ (cheiros no código).
Para a deteção de _code smells_ é necessário utilizar um conjunto de métricas extraídas sobre o código fonte de um
projeto Java.

##  [Que métricas são usadas?](#metricas)
<table role="table">
<thead>
 <tr>
<th>
Métricas</th>
<th>Descrição</th>
</tr>
</thead>
<tbody>
<tr>
<td><b><code>NOM_class</code></b></td>
<td>Representa o número de métodos por classe, incluindo inner classes. </td>
</tr>
<tr>
<td><b><code>LOC_class</code></b></td>
<td>Representa o número de linhas de código da classe, desde a declaração da classe ao último bracket, incluindo linhas vazias e comentários.</td>
</tr>
 <tr>
<td><b><code>WMC_class</code></b></td>
<td>Representa a complexidade ciclomática da classe: somatório dos <code>CYCLO_method</code> respetivos a todos os métodos da classe. 
</td>
</tr>
 <tr>
<td><b><code>LOC_method</code></b></td>
<td>Representa o número de linhas de código do método, incluindo linhas vazias e comentários. </td>
</tr>
 <tr>
<td><b><code>CYCLO_method</code></b></td>
<td>Representa a complexidade ciclomática do método. Considera que cada método começa com complexidade de 1. Aumenta a complexidade por 1 por cada <code>if</code> , <code>for</code>, <code>while</code>, <code>catch</code>, <code>? :</code>, <code>case</code>, <code>continue</code>, <code>&&</code> e <code>||</code> que aparece no código, ignorando comentários.  </td>
</tr>
</tbody>
</table>

Iremos considerar que, sempre que o valor de
uma métrica ou conjunto de métricas ultrapassar um determinado limite, estamos na presença de um sintoma de
defeito de desenho de software (_code smell_).