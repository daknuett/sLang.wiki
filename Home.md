## sLang - a new programming language

As `py register machine` is designed for education, what would be more interesting, than having a very own programming language for education?

The main goal is not to design a perfect, efficient and high level language, the main goal is to design a _educational_ language, to learn how

* A programming language is designed
* A programming language is transferred in assembly
* To write a compiler
* To optimize a compiler

## Specifications

As the language should be 

* easy to understand
* easy to compile

We came up with this design:

* comments are marked using `/* comment here */`
* Blocks are marked using Curly Brackets `{` and `}`
* functions are defined using
 * the Keyword `function`
 * a return value
 * a name
 * a list of arguments in parenthesis `(` and `)`
 * a block
* data types are `int`, `char` and `ptr`
* every  Statement has to be ended with a Semicolon `;`
* a block contains zero or more Statements
* there are the structures `if` and `else` and `while`
* to use inline assembly is the statement `__ASM__`.

The syntax is pretty related to `c`, but much  more simple ( especially for lexers and parsers).

So this is a sample of code:

    /* startfunction */
    #define __ASM__NOP  __ASM__("NOP")
    function void start()
    {
	    int f=45;
	    int b=foo(f);
	    char chr='c';
	    __ASM__NOP ;
	    HW_PR(b);
	    halt();
	    return;
    }

    function int foo(int arg1)
    {
	    int bar=10;
	    if(arg1>5)
	    {
		    bar += arg1;
	    }
	    else
	    {
		    bar -= arg1;
	    }
	    int i=0;
	    while(i<(bar/2))
	    {
		    bar += i;
		    i++;
	    }
	    return bar;
    }


    function void HW_PR(int arg)
    {
	    __ASM__("mov arg r0");
	    __ASM__("ldi 04 SFR");
	    return;
    }

    function void halt()
    {
	    __ASM__("ldi ff SFR");
	    return;
    }