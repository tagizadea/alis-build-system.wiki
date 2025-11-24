## Ali's Build System 0.7 ALPHA | Documentation

!!!*To use ABS, you just need to run app with one argument. That argument is the name of script file you want to start from and run. If you do not give that argument, ABS by default, will search for main.abs file in current folder*!!!

### Variable Declaration:

    let a;
To declare var you should end with semicolon and use *let* keyword.

    const a = 5;
   To declare constant var you should use *const* keyword and assign a value.

    let a;
    let b = a;
    const c = 7;

### Data Types:
ABS is dynamic type language. It means you do not need to define data type for variables. However, you still need to know data types to manage them. These data types are:

 - Number
 - String
 - Bool
 - Object
 - List
 - Functions

ABS is value/data driven scripting language. It means everything you interact is a data in your memory and you can assign any variable to it. It helps to make more abstraction and implement simple code. In ABS, you can return any these types as return value in functions as well.

Let's explain all data types one-by-one.

#### Number:
It is very simple data type you just use it for any numbers. For version alpha 0.7, its range is 64 bit signed numbers. It can store both integers and floating point numbers.

    let a = 5;
    const b = 5.5;
#### String:
Strings just store text. There is no fancy and special feature about string. Same as another scripting languages. To define string, you should use double quotes. For version alpha 0.7, there is no one quote and backstick.

    let a = "SALAM";

#### Bool:
Bools store only two values: *True* or *False*.

    let flag = True;
#### Object:
Object can store any structure and fully customizable. It stores any other data types with key/value architecture (similar to map or dictionary). To declare object, you need to open **braces**, and write key name and value. Structure of object is static, after declaration, you cannot change its structure.

    let o = {
        Name: "Ali",
        Age: 20,
        obj: {
	        acar: "Example"
        }
    };
#### List:
List can store any value dynamically. However, you can only push to back and pop from back. It is still under development and for performance, now it is limited to back methods. List has three methods in it: *size, push, pop*. To declare and use we need **square brackets**.

    let l = [1, 2, 3];
    let a = l[0];
List uses indices to address values. The range of indices are [0, List.size()].

#### Function:
In ABS, functions are separated to two types: **native functions** and **user declared functions**. In practice, there is no difference for user, but for backend native functions are C/C++ functions and have native performance. You can still assign it to any custom variable. It will just copy its address to it and call same function written in interpreter. Native functions are also features of build system, and helps user to track sources, make system commands, do some math and so on. On the other hand, we still need user declared functions for fully customizability and modularity. To declare a function, you need to use *fn* keyword before name and **brackets** and arguments in it. At the same time, you should write your code in **braces**.

    fn f(a){
	    a + 5
    }
In ABS, there is no void functions. Functions just return last statement's value, and you can just write a variable to return it. For version 0.7 alpha, there is no *return* keyword to break function, but there will in future versions.

Because of functions are value or data type in abs, you can establish a function which returns a function.

    fn maker(a){
	    fn add(b){
		    a + b
	    }
	    add
    }
    let x = maker(2);
    print(x(3))
The output of this code will be 5.

### Loops:
For version 0.7 alpha, there isn't for loop.

#### While:
Same as C/C++ , you just need to write *while* keyword, condition, and code in **braces**. If condition is *true*, then code will loop.

  

    while(True){
	    print("SALAM!", endl)
    }
This code will print "SALAM" string with loop.

#### Recursion:
ABS supports recursions and you can also make loops using it.

    fn factorial(a){
	    let x;
	    if( a <= 1 ){
		    x = 1
	    }
	    else{
		    x = a * factorial(a - 1)
	    }
	    x
    }

this is simple factorial implementation using recursion.

### Operators:
Arithmetic operators: +, -, *, /
Modulo operator: % (value should be integer)
Logical operators: &&, ||, ==, !=
Inverse operator: !

### Native Functions Reference:
**print:** just prints given value

**timeNow:** returns current system time

**floor:** floors given number

**max:** returns maximum of two values

**min:** returns minimum of two values

**system:** runs system command. You should give commands as a string

**track:** tracks source files and returns a string list which you need to compile. You should give string list as argument

