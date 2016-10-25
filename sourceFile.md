# Source file

A source file is a core file, which can be rendered according to given template and data files.
Source file can contain `@command` and `#template` invocations

Example:
```
Some text..

@date - here will  be inserted current date and time
#t|| first=first parameter |
 second 
 multiline
 parameter
 || - if template with name t is defined, it will be invoked, and parameters will be passed into the template
```
