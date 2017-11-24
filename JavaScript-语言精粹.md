浏览器
http://www.ruanyifeng.com/blog/2016/04/cors.html


Function.prototype.method  = function(name,func)
{  
    if ( !this.__prototype[name])
    { 
        this.prototype[name] = func;
    }
    return this;
 }


 Function.prototype.method(name,func) {
     this.prototype[name] =  func;
     return this;
 }

 var add = function( a, b){
    if (typeof a !== 'number'  || typeof b !== 'number'){
        throw{
            name:'TypeError',
            message:'add needs members'
        };
    }
    return a+b;

}

Function.method('curry', function() {
    var args = arguments,that = this;
    return function () {
        return that.apply(null, args.concat(arguments));
    };
});

var is_array= function(value){
    return value 
           && value === 'object' 
           && value.constructor === Array;
}


var is_array  = function(value) {
    return Object.prototype.toString.apply(value) === '[object Array]';
;}

Array.dim = function(dimesion, initial) {
    var a =[], i;
    for ( i = 0; i < dimesion; i ++) {
        a[i] = initial;
    }
    return a;
}

var myArray = Array.dim(10,0);




q1 javascript私有化变量 
q2 javascript 几种模式的this  get



调用一个函数会暂停当前函数的执行，传递控制权和参数给新函数。除了声明时定义的形式参数，每个函数
还接受两个附加的参数： this ，arguments。参数this在面向对象编程中非常重要，它取决于调用的模式。
在javascript中一共有4种调用模式
                     1.方法调用 2.函数调用  3.构造器调用模式 4.apply调用模式

                     实际参数 arguments 形式参数params

The Method Invocation Pattern

var myObject ={
    value : 0,
    increasement :function( inc) {
        this.value += typeof inc === 'number' ? inc : 1;
    }
}


myObject.increasement();
myObject.increasement(2);


 方法可以使用this访问自己所属的对象，所以它能从对象中取值或对对象进行修改。
 this 到对象的绑定发生在调用的时候. very late binding使得函数可以对this高度复用。
 通过this可取得它们所属对象的上下文的方法称为公共方法。


 函数调用模式
 The Function Invocation Pattern
 当一个函数并非一个对象的属性时候，那么它被当做一个函数来调用
 var sum = add（3，4）;
 此模式调用函数时，this被绑定到全局对象。这是语言设计上的一个错误。倘若语言设计正确那么当内部函数被调用时，this应该绑定到外部函数的this变量。

myObject.double = function() {
    var that = this;

    var helper = function() {
        that.value = add(that.value,that.value);
    }
    helper();
}

构造器调用模式
The Constructor Invocation Pattern
javascript是一门基于原类型的语言。 这意味着对象可以直接从其他对象继承属性。该语言是无类型的。
这偏离了当今编程的主流风格。当今大多数语言都是基于类的语言。


构造函数

var Quo = function(string) {
    this.status = string;
}

Quo.prototype.get_status = function () {
    return this.status;
}

var myQuo = new Quo('confused');
console.log(myQuo.get_status());


method function constructor apply

apply调用模式
The Apply Invocation Pattern
因为JavaScript是一门函数式的面向对象语言，所以函数可以拥有方法

var array = [3,4];
var sum = add.apply(this,array);

apply方法让我们构造一个参数数组传给调用的函数。它也允许我们选择this的值。apply方法
接收两个参数，第一个是要绑定给this，第二个是一个参数数组。


var statusObject = {
    status: 'A-ok'
};

var status = Quo.prototype.get_status.apply(statusObject);

