**As of Q Syntax 0.03, this page is no longer relevant**

Probably the most important word in the q language is 'define' as it is used to create variables, change variable values, create templates, change values inside templates, create different kinds of loops, initiate conditional statements and many other powerful things in q.

Here is a simple breakdown of how the define statment works:

	define [what you are changing/creating] as 'the name you want to assign it' with options [some options go here]

The first part of the define statment which in the example above is referred to with [what you are changing/creating] is used to specify - well, what you want to change/create. You use keywords to describe what you want to target in your define statement. The simplest example of a valid option to place between the first set of square brackets would probably be <code>[string]</code> or <code>[integer]</code> or <code>[array]</code>.

All three of these options are data types, as you can see. That is a easy way of summarising what to put in-between the first set of brackets - but the actual criteria is more complex. For example, you could also put [unsigned string template] or [signed string function]. This probably just makes it harder to understand what to put inside the first set of brackets.

The order of the words within the first set of square brackets is always from the most exact keyword - as in the one that describes the (typically) most important part of the keyword based description of the intended target of the define command - for example, in a three word long description of a target, the first word would typically describe the data-type such as unsigned or signed, or it would describe the importance of the thing you are targeting - such as <code>main</code> or <code>initial</code>