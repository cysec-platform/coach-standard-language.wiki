# Language

This document aims to describe the CSL language constructs.

## Lines

A CSL program consists of a sequence of lines.
The line is the core language construct of CSL.

A line has three parts: A condition, a name and a statement.
They are separated by a colon and terminated by a semicolon.

```csl
someCondition : lineName : statement();
```

Multiple lines can simply be written underneath each other.

```csl
someCondition : lineName : statement();
anotherCondition : lineName2 : anotherStatement();
```

Lines work like this:

All lines with the same name belong together.
For each group of lines (with the same name) the conditions are checked top to bottom.
The first line which has a valid condition is executed.
This means the statement of the line is executed.
All lines of the same name that come after first valid condition are ignored.

Let's look at an example:

```csl
condition1 : line : statement();
condition2 : line : statement();
condition3 : line : statement();
condition4 : line : statement();
condition5 : line : statement();
```

Let's suppose that condition three and five are valid.
In this case only the statement of line three is being executed.
The fifth line is ignored because it has the same name as the already executed line three.

```csl
condition1 : line1 : statement();
condition2 : line2 : statement();
condition3 : line3 : statement();
condition4 : line4 : statement();
condition5 : line5 : statement();
```

If all lines in a program have different names then all lines with valid conditions are executed.
This is because there will be never two lines with the same name and therefore there can never be a conflict between two lines.

Lines behave similarly to if-else chains in other languages

```csl
condition1 : line : statement();
condition2 : line : statement();
condition3 : line : statement();
condition4 : line : statement();
condition5 : line : statement();
```

is roughly equivalent to this pseudocode:

```
if (condition1) then statement()
else if (condition2) then statement()
else if (condition3) then statement()
else if (condition4) then statement()
else if (condition5) then statement()
```

Instead of executing a single statement lines can execute whole blocks of code:

```
someCondition : name : {
    statement1();
    statemnet2();
};
```

Blocks are simply a sequence of statements executed from top to bottom.
Sequences inside a block are separated by semicolons.

## Common patterns

As shown above multiple lines with the same name behave like an if-else chain.

There are other structures that we can create using lines.

If you want to simply execute some code there's no direct way to do that.
But you can create a new line whose condition is always true by using the `TRUE` literal.
It's important that the name is unique so it doesn't collide with other lines.

```csl
TRUE : thisIsAlwaysExecuted : statement();
```

If you want to run multiple statements unconditionally you can use a block:

```csl
TRUE : globalUnconditionalExecutionBlock : {
    statement1();
    statement2();
    statement3();
};
```

Using the `TRUE` "trick" you can add a default case to if-else chains:

```csl
condition1 : line : statement();
condition2 : line : statement();
condition3 : line : statement();
TRUE : line : defaultStatement();
```

This is roughly equivalent to

```
if (condition1) then statement()
else if (condition2) then statement()
else if (condition3) then statement()
else defaultStatement()
```

Because the names of lines are very important because the name affects whether a line is executed or not 
it is common practice to use long names with prefixes.

It's important to make sure that there's no name collision.
If there is and the user doesn't notice the program will fail silently because it's not an error for two lines to have the same name.
It simply changes the semantics.

## Values and Types

There's a limited number of types available in CSL and there's no way for users to define their own types.
The types are:

- INTEGER
- FLOAT
- BOOL
- STRING
- NULL

We have already seen the BOOL type in the previous section.
Conditions are of type bool.
If they are not the execution of the program will fail.

There's no static type checking in CSL.
All type checking is done dynamically.

For all types there are literal expressions to create values of that type.

- INTEGER: 42
- FLOAT: 3.14
- BOOL: TRUE
- STRING: "Some text"
- NULL: NULL

## Commands

Apart from lines the most important language construct are built-in commands.
Commands are statements that can be used to actually do something.
There's a similarity between commands and what would be called functions in other languages.
Functions can take parameters, and they can return a value.

All commands are separately described on their own wiki page.
Here are a few example for important commands.

The `set("varName", "value")` command can be used to set a variable to a value.
Variables are global to the executor context.
This means when a variable is set in a questions logic it will be available in other questions or even the global
part as long as the CSL code is executed in the same coach and the coach is not reset.
This features can be used to keep state across multiple executions of CSL in the same coach.

Variables set using `set` can be retrieved using `get("varName")`.

```csl
TRUE : someLineName : {
    set("myVar", 5);
    set("myVarGreaterThanThree", greaterThan(get("myVar"), 3));
    // myVarGreaterThanThree now contains the value TRUE
};
```

