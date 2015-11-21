In Q PL, your code is divided up into a number of sections. Although this might seem to be purely for easy readability, when you do not comply to a valid sectioning setup in your code files, your Q PL code will fail to compile.

A simple section identifier looks like the example below.

    section "mySection" {
        ## Your Code Here
    }

The above code example is a valid declaration for a section called `mySection`. This is obviously not a required section but each required section in a Q PL code file is discussed below in the appropriate section of the file.

# The Meta Section

Within the `meta` section of a Q PL file, you are able to declare metadata that the compiler will read but not put into the final output. Unlike comments, the compiler understands what you put in the meta area but like comments, it is not put into the final output. 

A `meta` section is required in every Q PL file since the file extension for all code in Q OS is `.code` and the compiler needs to know what kind of code you have in your file. A valid `meta` section is shown below.

    section "meta" {
        make meta language;
        set language = 'q';
    }

The above example is the minimum amount of code you can have in your `meta` section for your code to compile. Without this, the compiler will not know what language you are programming in and thus will fail to compile and generate an error log. If you want to include more information in your `meta` section, however, it is perfectly accepted by the compiler so long as you do not use `make` statements that are not listed below.

    ## This is the only required make statement 
    make meta language;

    ## These ones are optional if you want to add more information to the meta area of your code
    make meta title;
    make meta author;
    make meta description;
    make meta keywords;

If you create variables in the `meta` section that do not have the names listed above, it will likely generate warnings or errors and prevent your code being compiled correctly.

