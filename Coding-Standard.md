# Coding Standard-JAVA

### Prepared by: Talvia Tasnim Prantee(TT), Rubaida Ferdous(RF)

### Naming Conventions

### Variable Name

All variable name should be in lower case. For multiple word variable should in “lower_case_with_underscores”.

**Example**:

rose_is_a_flower

For Boolean type variable name should start with “is/has/have”. (if it’s not necessary then you can use general naming convention).

**Examples**:

is_valid = True

### Constants Name

Constants are usually defined on a module level and written in all capital letters with underscores separating words.

**Examples**:

MAX_PRICE 

TOTAL

### Class layout

### File names

The file must be named after the class it represents. As for most cases each file contains only one class, this is an easy naming convention. For nested or inner classes the name of the main class must be the name of the file.

Class names should normally use the **Pascal Casing** convention.

**Example**:

class MyClass:

….x = 5

### Package and Import statements

The first non-comment line of most Java source files is a package statement.

**Example**:

package org.apache.ace.core.ui;

import java.awt.Frame;

import java.io.InputStream;

### Comments

single line comments

**Example**:

int a; // acceleration of the car

// all names that should be searched

String[] names;

### Conditions

if, if-else, if else-if else statements

if (condition) {

    statement1;

    statement2;
}

else {

    statement3;
}

if (condition) {

    statement1;

    statement2;
}

else if (condition1) {

    statement3;

    statement4;
}

else {

    statement5;

    statement6;
}

### Methods

Methods should be verbs in mixed case with the first letter lowercase. 

**Example**:

runFast();

setBackground();

isOptional();

### Exception Names

Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).

### Indentation
Use 4 spaces per indentation level.

**Example**:

if (this_is_one_thing and

...that_is_another_thing):

...do_something()



