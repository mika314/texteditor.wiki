## C++ Style Guide
### The Headers Guard
To preventing multiple inclusion of headers `#pragma` once directive is used.

### File Names
File names should be all lowercase and should include underscores between words: `color_space.cpp`, `base_process_handler.hpp`

### Type Names
Type names start with a capital letter and have a capital letter for each new word, with no underscores: `MyExcitingClass`, `MyExcitingEnum`.

#### Variable Names
Variable names start with a lowercase letter and have a capital letter for each new word, with no underscores: For instance: `myExcitingLocalVariable`, 
Private class members should end with underscore suffix: `myExcitingMemberVariable_`.

### Constant Names
Constant names start with a capital letter and have a capital letter for each new word, with no underscores: `DaysInAWeek`.

### Function Names
Functions and class methods start with a lowercase letter and have a capital letter for each new word, with no underscores: `myExcitingFunction()`, `myExcitingMethod()`, `myExcitingMemberVariable()`, 
`setMyExcitingMemberVariable()`.

### Namespace Names
Namespace names start with a capital letter and have a capital letter for each new word, with no underscores: `MyAwesomeProject`.

### Enumerator Names
Enumerators should be named like constants: `EnumName`, `ColorRed`.

### Abbreviation
Abbreviation should be treated like words: `afpServer`, `restApi`, `BaseXmlParser`, `xml_parser.hpp`, `HttpApi`.

### Macro Names
They're like this: `MY_MACRO_THAT_SCARES_SMALL_CHILDREN`.

### Spaces vs. Tabs
Use only spaces, and indent 4 spaces at a time.

### Pointer and Reference Expressions
No spaces around period and arrow. 

### Tips
* Don’t use `#define` for declaring constants. Use `enum`, or `const` declaration.
* Don’t use `using namespace` in headers files. 
* Don’t add auto-generated files to the git repository
* Try to avoid C style cast