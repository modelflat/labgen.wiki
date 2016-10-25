# Template files

Template file can contain template definitions only. All text that is not inside template definition brackets will be
simply ignored.

## Template variable definition syntax
```
##<name>
[++<parameter name>]
...
plain text with command @invocations and parameter %%injections
...
##
```
`name` - identifier of this template object

## Template parameters:
Let's look at sample template:
```
##template1
++a
++b = default b
++c
Arguments for this templates are: a=%%a, b=%%b, c=%%c... but there are also d=%%d and 
++d = default d
++e
e=%%e too! This - ++f - is not a parameter definition, though.
And here goes command invocation: @date
##
```
Template parameter definition can appear at the beginning of line only.

In this example, `a`, `b`, `c`, `d` and `e` are _template parameters_. Parameters `b` and `d` are provided with default value. That means they could be omitted when template are invoked. Those parameters which do not have default value is required to be provided on template invocation.

On invocation, template should be provided with required parameters. A parameter could be passed by key, or by its position which is determined by parameters' definition order, e.g. in our example parameters `a`-`e` will have positions 0-4 correspondingly.

The following are all valid invocations for `template1`:
```
#template1|| value a | value b | value c | value d | value e ||
params inside template: a=value a; b=value b; c=value c; d=value d; e=value e

#template1|| a=value a | b=value b | c=value c | d=value d | e=value e ||
params inside template: a=value a; b=value b; c=value c; d=value d; e=value e

#template1|| value a | value b | value c | e=value e ||
params inside template: a=value a; b=value b; c=value c; d=default d; e=value e

#template1|| a=value a | c=value c | e=value e ||
params inside template: a=value a; b=default b; c=value c; d=default d; e=value e
```

## Command invocations
Command invocations in template's body are resolved the same way as they do in [source file](https://github.com/modelflat/labgen/wiki/Source-Files).

## Nested templates:
Templates can invoke other templates. Recursive calls are not allowed.

## Options
**NOTE: Options could be removed later prior to usage of commands.**

An option is an instruction to template to perform some preprocessing on its body. For now, the only option is `wrap-newlines`, which adds newlines to the beginning and end of template body.

Syntax:
```
##some_template
@@wrap-newlines
... template body ...
##
```