## Basics
You **must** have a semicolon at the end of each line. Whitespace does not matter. You can use the keyword `display` to print things into the console.

This is how you do Hello World in Cobalt.
~~~
display: "Hello, World!";
~~~
## Types
### Numbers
The operators are `+`, `-`, `*`, `/`, and `%`. Parentheses (`()`) can be used for grouping. Here are some examples:
~~~
6-3 = 3
3+3 = 6
5*5 = 25
4/2 = 2
17/3 = 5
17.0/3.0 = 5.66666666666666
50-5*6 = 20
(50-5*6)/4 = 5
~~~
Notice how floats return floats, but integers round down.
### Strings
To define a string use quotes(`"text"`). Here is an example:
~~~
"Hello, world!"
~~~
## Variables
### Defining variables
Use the `var` keyword to define variables. A variable can be a string, an expression, or a number. Here is an example:
~~~
var x = "Hello world";
var y = 10;
var z = 10/2;
~~~
### Referencing variables
Use the `@` symbol to reference a variable. The variable **must** be defined before it is referenced. For example:
~~~
var x = "I am a variable";
display:@x
~~~
Would work because the variable `x` is already defined.

Meanwhile:
~~~
display:@x;
~~~
Would not work because the variable `x` has not been defined.
## Keywords
### Display
The display keyword shows in the console what it is given. For example:
~~~
display:"Hello World";
display:30;
display:3+4;
~~~
Would output:
~~~
Hello World!
30
7
~~~
You can display strings, numbers, expressions, and variables``(for now)``.
### Displaying variables
If a variable is a number or an expression you can use the `+-*/%` operators. For example:
~~~
var x = 3;
display: x + 4;
display: x * 5;
~~~
Would display:
~~~
7
15
~~~
You can also display a variable plus(`+`) a string. Here is an example:
~~~
var x = "Hello, "
display: @x+"World!"
~~~
Would print:
~~~
Hello, World!
~~~
Currently, you still cannot display a string plus a variable:
~~~
var x = "World!"
display: "Hello, "+@x;
~~~
Would give you an error.
### User Input
To get user input, use the keyword `input`. The arguments for this function are the display text, the variable you want to create, and the type it's going to change to and be used for. For example:
~~~
var fav_num = "";
input: "Enter Your favourite number: ", @fav_num, str;
display: @fav_num + " is your favourite number!";
~~~
Will return:
~~~
Enter Your favourite number: 9
9 is your favourite number!
~~~
The variable `fav_num` is changed by the input function.
## Conditionals
### Conditions
The `==` is equivalent to equals. For example:
~~~
30 + 5 == 35
~~~
Would return `true`. While:
~~~
30 + 5 == 34
~~~
Would return `false`.
Here is a handy chart for all the keywords:
~~~
== equal to
!= not equal to
< less than 
<= less than or equal to 
> greater than
>= greater than or equal to
&& and
|| or
~~~
### If Statements
If statements look like this:
~~~
if: condition {
  Stuff to run
}
~~~
You do not have to indent in the if statement.
