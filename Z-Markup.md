# Markup

By default, Z files are markup languages. Programming and styling can be inserted using `$` symbols or braces `{ }`. 

It's notation is highly similar to markdown, to make it easier to learn for those that understand markdown. In addition to the markdown notation, it includes: 

* Coloured text via markdown's link notation.
* Code blocks via braces `{ }` to substitute for JavaScript for programming. 

## Special Characters

Special characters are characters typically used for other aspects of code, like links and code insertions. All special characters can be written in text by preceding them with a backspace `\`, including the backspace itself. 

## Colored Text

For coloured text, simply use the notation used for links, and substitute the link with a color after the `#` symbol. The hexadecimal color format may be used for arbitrary colour selection in RGB format.

The following two lines are interpreted the exact same way.
```
This is a warning: [**Do not click the button below**](#red).
This is a warning: [**Do not click the button below**](#ff0000).
```