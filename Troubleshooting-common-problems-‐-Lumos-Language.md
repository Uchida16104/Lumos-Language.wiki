<h2>case1: <br><code>for i=1to5{let square=i*i}</code></h2>
<h5>error message: <br>! Invalid expression: for i=1to5{let square i*i}</h5>
<h3>>> Please check whether there are spaces in the code.</h3>
<h4>Correct code: </h4>
<code>for i = 1 to 5 {  let square = i * i  }</code>
<h2>case2: <br><code>let x = 5 while (x < 10) {
 let x = x + 1
 } x</code></h2>
<h5>error message: <br>
<ol>
<li>! Invalid expression: while (x < 10) {</li>
<li>! Invalid expression: x + 1</li>
<li>! Invalid expression: }</li>
</ol></h5>
<h3>>> Please write Lumos language code in a single line. If there are multiple syntaxes, execute the previous code once, press Enter, and then execute the next code.</h3>
<h4>Correct code: </h4>
<ol>
<li><code>let x = 5</code></li>
<li><code>while (x < 10) {  let x = x + 1  }</code></li>
<li><code>x</code></li>
</ol>