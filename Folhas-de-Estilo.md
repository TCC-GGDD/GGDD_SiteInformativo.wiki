### Geral
- Nome de variáveis significativos.  
`menuPrincipal` e não `mnPrcpl`
- Variáveis em Camel Case.  
`menuPrincipal` e não `menu_principal`

### HTML
- Não utilizar espaçamento nos seletores das tags.
```html 
<div class="ex">
``` 
&nbsp;&nbsp;&nbsp;&nbsp;e não

```html 
<div class = "ex">
```
- Utilizar sempre aspas duplas.
```html 
<div class="ex">
```
&nbsp;&nbsp;&nbsp;&nbsp;e não

```html 
<div class = 'ex'>
```

- Nomes de <i>class</i> devem estar totalmente em minúsculo.
```html 
<div class="imgprincipal">
``` 
&nbsp;&nbsp;&nbsp;&nbsp;e não

```html 
<div class = "imgPrincipal">
```


### CSS
- Adicionar espaço entre seletor e "{".
```css
.seletor {
```
- Agrupar seletores todos em uma linha e suas propriedades em sua própria linha.
``` css
.seletor1, .seletor2 {
   prop1;
   prop2;
}  
``` 
- Estilos filhos ou relacionados devem ser identados.

``` css
.seletor1 {
   props;
}
   .seletor1 a {
      props;
   }
```

### Javascript
- Abertura de chaves na mesma linha e espaçado.

```javascript
funcao() {
``` 
- Separar com espaços as variáveis e valores dos sinais "=" "!=" e derivados.

```javascript
if(variável = valor) {
   x = false;
}
``` 
&nbsp;&nbsp;&nbsp;&nbsp;e não

```javascript
if(variável=valor) {
   x=false;
}
```


- Utilizar chaves mesmo que o trecho de código possa funcionar ser elas.

```javascript
if(condição) {
   x = false;
}
``` 
&nbsp;&nbsp;&nbsp;&nbsp;e não

```javascript
if(condição)
   x = false;
```