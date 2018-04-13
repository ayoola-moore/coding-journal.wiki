* The best way to explain JSX are more like the weird looking syntax that almost looks like someone is assigning some html looking element to Javascript directly. It's the mixture of javascript syntax with html; and React support it. That is why a variable could look like 
```js 
const myConst = <h1> hey </h1>
and 
const myArr = [<div> Array 1 </div>, <div> Array 2 </div>, <div> Array 3 </div> ]
```
> Ultimately,Jsx are converted into object, and as such, since they are recognizable by React, they can be use where React is in scope. Thus, Jsx can not be used 

* return() expect an expression, that is why a ternary operator can be used, while an if statement, can't
* Multiple elements can be rendered via an array wrapped inside a single element. It's common practice to do something like
```js
        let someArray = [<div>kddk</div>, <div>whooo</div>, <div>sshhee</div>]

        let b = (<div> {someArray} </div>)
        return b
```