## case1: 

```basic
for i=1to5{let square=i*i}
```

##### error message: 

```html
! Invalid expression: for i=1to5{let square i*i}
```


### >> Please check whether there are spaces in the code.
#### Correct code:

```basic
for i = 1 to 5 {  let square = i * i  }
```

## case2: 

```javascript
let x = 5 while (x < 10) {
 let x = x + 1
 } x
```

##### error message:

<ol>
<li> 

```html
! Invalid expression: while (x < 10) {
```

</li>
<li>

```html
! Invalid expression: x + 1
```

</li>
<li>

```html
! Invalid expression: }
```

</li>
</ol>

### >> Please write Lumos language code in a single line. If there are multiple syntaxes, execute the previous code once, press Enter, and then execute the next code.
#### Correct code (Execution order):
<ol>
<li>

```javascript
let x = 5
```

</li>
<li>

```javascript
while (x < 10) {  let x = x + 1  }
```

</li>
<li>

```javascript
x
```

</li>
</ol>