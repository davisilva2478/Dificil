# Dificil

## 1.construção de textos parágrafos com HTML

### A.criação de parágrafos ou frases

#### Exemplo:
```html
<p id = "p1" onclick = "mudar_cor()"> Aqui vai quaquer texto ou frase que queira</p>
```
### B. Adicionando CSS aos parágrafos  

### B. exemplo Adicionando adicionando cores:
```css
#p1 {

color: blue; 

}
```
### C. adicionanado javascript aos parágrafos

#### Exemplo mudando de cores:
```js
function mudar_cor(){

 document.getElementById ("p1").style.color = "brown";

}
```
#### Observe que o mesmo p1 está sendo repetido no HTML, CSS e JavaScript!!!

<br>

## 2. construção de titúlos e subtitúlos 

### A. Toda página possui um único tema. Para isso, use h1.
```html
<h1 id = "h1" onclick = "mudar_h1()" > tema da minha página</h1>>
```
<br>

### B. Adicionando CSS ao tema 

#### Exemplo adicionado um tipo de capitalização:
```css
#h1{

     text-transform: lowercase;

}
```
<br>


### C. Adicionando Javascript ao tema


#### Exemplo mudando a capitalização padrão do CSS:
```js
function mudar_h1(){

   document.getElementById("h1").style.textTransform = "uppercase";

}
````
### D. toda página pode ser subtítulos  para cada pedaço de conteúdo, assim como um mercado possui um nome para cada corretor. Para isso, use h2.

```html
<h2 id = "h2" onclick ="mudar_h2()"> subtílo da seção de frutas </h2>
```
<h2 id ="h_2" onmouseenter="mudar_h_2()"> subtítulo da seção de frios </h2>

<br>

### E. Adicionando CSS aos subtítulos

#### Exemplos adicionando cor de fundo e alterando alinhamento:
```css
#h2{

background-color: cyan;

}

#h_2{

text-aling: right;

}
```
<br>
 
 ### F. Adicionando  JavaScript ao subtítulos


#### Exemplo mudando a cor de fundo e o alinhamento padrão de CSS.
```js
function mudar_h2(){

    document.getelementById ("h2").style.backgrounsColor = "yellow";

}

function muadr_h_2(){

document.getElementById("h_2").style.backgroundColor = "left";

}
```

<br>

## 3.construção listas ordenadas e descordenadas 

<br>

### A) listas Ordenadas: agrupar atens que possuem uma relação de ordem crescente ou decrescente entre si.

### Exemplo 

```html

<h1> Seleções nacionais mais vendedores da copa do mundo FIFA: </h1>

<ol id= "ol1" onclink ="mudar_ ol1()">

<li> Brasil - 5</li>
<li> alemanha - 4</li>
<li> itália - 4</li>
<li> Argentina - 3</li>
<li> Uruguai - 2</li>
<li> françã - 2</li>
<li> Espanha - 2</li>
<li> Iglaterra - 1</li>

</ol>
```
### B) Customizando com css

#### Exemplo alterando o tipo de ordenamento e sua cor: 
```
#ol1 {

list-style-type: lower  alpha;

}

#ol1 > li::marker{


color: red;

}
```
<br>

### C) Adicionando interação com JS.

#### Exemplo modificando o tipo de ordenamento:
```
function_ol1(){

document.getElementById("ol1").style.listStyle= "decimal";

}
```
<br>

### D) Listas não ordenadas: agrupar itens que não possuem uma relação de ordem crescente ou decrescente entre si.

### Exemplo

```html
<h1> Os assuntos mais comuns em estátisticas</h1>

<ul id= "ul1" onclik = "mudar_ul1()">

<li> média </li>
<li> moda </li>
<li> mediana </li>
<li> variãncia </li>
<li> Amostragem </li>
<li> desvio padrão </li>
<li> intervalo de confiança </li>

</ul>

```
<br>

```css
#ol1{

list-style-typer: square;

}

#ul1 > li::marker{

color: coral;

}
```
<br>

### F) Adicionando interação com JS.

#### Exemplo modificando o símbolo de destaque 
```js
function mudar_ul1(){

document.getElementById("ul1").style.listSleType = "circule";

}
```
