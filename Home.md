# 介绍JS中的let变量:
let var1 [= value1] [, var2 [= value2]] [, ..., varN [= valueN]];
let允许你声明一个作用域被限制在块级中的变量、语句或者表达式。在Function中局部变量推荐使用let变量，避免变量名冲突。
作用域规则
let 声明的变量只在其声明的块或子块中可用，这一点，与var相似。二者之间最主要的区别在于var声明的变量的作用域是整个封闭函数。

***

function varTest() {

    var x = 1;
    if (true) {
        var x = 2;       // 同样的变量!
        console.log(x);  // 2
    }
    console.log(x);  // 2
}

function letTest() {

    let x = 1;
    if (true) {
        let x = 2;       // 不同的变量    
        console.log(x);  // 2  
    }
    console.log(x);  // 1
}


# 数组有四种方式：

`var arr1 = new Array('a', 'b', 'c');    //这是一个预定义的数组，在创建时初始化`
`var arr2 = ['a', 'b', 'c' ];       //同样是在创建时初始化，但是这种创建更为简洁直观`
`var arr3 = new Array( );   var arr4 = [ ];     //这两种是创建空的数组`

在数组操作中，最值得注意的是下标的使用，容易出错
对象的创建，一般推荐使用

`var people = {name : 'Tom', age : 21 , eat : function(){  }    }`

也可先创建对象再追加属性和方法

`var people = new Object();`
`people.name = 'Tom';   `
`people.age = 21;  `
`people.eat = function(){  }`
