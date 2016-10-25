Template file can contain template definitions only. All text that is not inside template definition brackets will be
simply ignored.

* Template definition

Syntax:
```
##<name>
[++<parameter name>]
...
plain text with command @invocations and parameter %%injections
...
##
```

* Parameters:

_name_ - identifier of this template object

Template parameters define the list of parameters which can be passed to template on its invocation. Parameters can
be passed positionally only, in exact order in which they are defined in the lines in the beginning of a template.
Parameters can then be injected into template text with %% prefix:
```
    %%<parameter name>
```

* Nested templates:

Templates can invoke other templates. Recursive calls are not allowed.
