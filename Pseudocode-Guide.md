Pseudocode is a useful early step in designing and planning computer programs. The idea is that it is easier and more natural to think in terms of an algorithm (the steps to achieve a solution) rather than in terms of actual computer code.  

Writing code _after_ writing pseudocode should be a simple translation process – converting the algorithm to a program in a specific language. The exact implementation will depend on the language, which is why pseudocode should be "language agnostic".  
A programmer should be able to implement (code) a solution from a well-written algorithm (pseudocode) without having to solve any more problems (only trivial ones).

Here is one student's reflection about the value they found in writing pseudocode:

> The pseudocode helped me more than I expected. In the past I have sometimes thought of pseudocode as something you write because the assignment asks for it, rather than something that actually helps with programming. With this assignment, I started to see how it can help me work out the logic before worrying about getting the Python exactly right.

There are no *rules* to produce "perfect" pseudocode, since it doesn't have to compile, but this document provides guidelines for writing *good* pseudocode. You are expected and required to follow this guide in CP1401/CP5639 at JCU.

# Attributes of Good Pseudocode

1. Completeness as a solution
2. General concepts and conventions
3. Clarity, explicitness, and good formatting
4. Concise expression
5. Parsimony
6. Good organisation

## 1. Completeness as a solution

Pseudocode must solve the problem at hand using well-defined operations. The programmer who translates pseudocode should be able to do so almost mechanically. There should be no need to develop algorithms or solve problems at the programming stage.

Software development is a multi-stage process, and most of the hard work should take place during design, rather than construction. There's an analogy here to writing, say, an essay. The hard part is coming up with your ideas and arguments; getting the grammar and spelling right should be the easy part. In software development, the design of algorithms is the hard part, and the translation to a programming language implementation should be easy.

**Bad**

    Calculate the tax

**Good**

    tax = income * TAX_RATE

## 2. General concepts and conventions

Pseudocode should not be specific to a particular programming language; it should use general concepts and conventions.

**Bad**

    import random module
    temperature = random.randint(LOW, HIGH)

**Good**

    temperature = random integer between LOW and HIGH inclusive

Why is `import random module` bad?  
Not every language has a random module, and even if they all did, importing that module is not an essential part of the algorithm. You're not telling the programmer how to write a program, you're telling her how to solve a problem. You can assume that the programmer who implements your pseudocode has enough intelligence and knowledge to use the tools available in her programming language.

## 3. Clarity, explicitness, and good formatting

Pseudocode needs to be well-indented, well-spaced and be consistent in style, so that it doesn't confuse or annoy the programmer who reads it. Variable names must be consistent and clear, and be used explicitly.

**Bad**

    if a     >  B             # poorly spaced
        print message         # unclear (what kind of message?)
        get x                 # poor variable name
        if this is "y"        # not explicit, what is "this"?
        vent the gas          # not explicit
      print last message  # is this meant to be inside or outside the if?... we can't be sure

**Good**

    if pressure > CRITICAL_PRESSURE
        print critical error message
        get vent_gas_choice
        if vent_gas_choice == "y"
            vent_gas()
    print farewell message

You must not refer to things that don't exist or use different names for the same thing.  
**Consistency is required.**

**Bad**

    get the user's choice
    if choice is 'Q'
        print total

In the bad example above, we refer to `choice`, which doesn't exist. It _might_ be the same as `the user's choice` but we can't be sure. A programmer should never have to guess if this is the same or different. **Be consistent**.  
`total` doesn't exist, so we can't use it. All variables, including CONSTANTS, must be introduced appropriately (as is also the case in code).  
NOTE that some of our examples here are only parts of full pseudocode, so you will see places where we do refer to non-existent names, but this is not a mistake; only an incomplete example to focus on the bit we're concerned with.

**Good**

    total = 0
    get choice
    if choice == 'Q'
        print total


> [!NOTE] 
> In pseudocode, variable names do not have to be in any specific style like camelCase or underscore_case (e.g., "ventGasChoice", "vent gas choice" or "vent_gas_choice" are all fine).  
> This is part of being language independent – there is no fixed or language-related convention.  
> However, it is convenient to use the convention for the language you expect to implement in since you can copy and paste into code more easily. So, for CP1401 & CP1404, use `python_conventions`.

## 4. Concise expression

Pseudocode should be concise. Write instructions as simply as you can without sacrificing clarity.

**Bad**

    get input from the user and store it in a variable called "value"
    store the number one in a variable called "value"
    calculate the sum of a and b and store it in c

**Good**

    get value
    value = 1
    c = a + b

The "Good" example looks a lot like Python code, and that's OK.  
You don't have to go out of your way to make pseudocode look unlike code.  
Just be simple, conventional and clear.

## 5. Parsimony

Pseudocode should solve the problem, but that's it! There should be no superfluous material. It's OK to have comments in pseudocode, but the instructions themselves should not speak about the intention.

**Bad**

    if x < LEFT_BOUND or x > RIGHT_BOUND then the train could derail
        haltTrain() to stop the train from derailing

**Good**

    if x < LEFT_BOUND or x > RIGHT_BOUND
        haltTrain()

There should be no instructions that don't achieve anything.

**Bad**

    Define the constants

"Define the constants" is bad because the programmer knows she has to define these. Such a statement adds no information. Statements like the above often occur when software developers work backwards from the code when writing their pseudocode. What we would need, are the actual CONSTANT definitions.

**Good**

    TAX_RATE = 0.1

## 6. Good organisation

Pseudocode should be organised into appropriate functions, as is the case for code. There should be a one-to-one mapping between functions in pseudocode and functions in code. I.e., if `do_something` is a function in pseudocode, then it should appear as a function in the code, and vice versa.

The pseudocode within functions should have the quality attributes already discussed. Each individual function should be specified separately; the pseudocode for a function should not be written where it is called.  
When writing pseudocode for functions, make sure to include any parameters (see examples below).

# Pseudocode Patterns

## Comments

Comments are almost never needed, but if you feel they are really helpful, write them on their own lines, surrounded by parentheses.

    (Check if the train is about to derail and stop it)

## Console input: how to get data into a variable

    get name
    get age

If you need to get multiple inputs, you can put them together on one like:

    get name, age, salary

## Console output: how to display a variable or message

    print "Hello world"
    print name
    print venting gas message

If you need to print multiple outputs, just put them together on one like:

    print name, salary, bonus

**Do not** write pseudocode with specific details about print formatting, because that's not the focus of an algorithm.

**Bad**

    print "Thank you", name, "." 
    print "Your salary is ${salary}" (formatted as currency to 2 decimal places)

**Good**

    print name, salary

> [!NOTE] 
> It is not necessary to replicate the interface details in pseudocode.  
> The programmer should have access to that part of the planning, and so will know what the "venting gas message" is, or how to to format currency values.  
> Including large quotes or details for formatting makes pseudocode harder to read.  

There are no required words, so `print`, `display` or similar are all acceptable, but be consistent within one program and always follow the style presented here.  
`print` is preferred because it's universally understood and it matches our most common language, Python.

## Arithmetic

    gross = hours * rate
    nett = gross – tax
    average = total / count

## Decision Structures

    if age >= 65
        price = price – seniorDiscount

    if temperature > 60
        print "Too hot!"
    else if temperature < 40
        print "Too cold!"
    else
        print "Just right :)"

Strings like "Too hot!" are short enough that they don't detract from readability, and so can be directly included.  
Note that we can use `else if` but NOT `elif` because that is specific to Python and not normal English.

## Repetition Structures

    # Standard while loop
    total = 0
    get price
    while price > 0
        total = total + price
        get price

    # Iterating through a collection of existing data
    for each grade in grades
        print grade

    # Iterating a number of times where we need the counter / current value, like `for i in range(1, n+1)`
    for i from 1 to n
        print i

    # Iterating a number of times where we don't need the counter, like `for i in range(n)` where we don't use i
    repeat n times
        print horizontal line

## Function definitions

    function do_something(x, y)
        return (x + y) * (y – x)

## Function calls

In most cases, function calls look exactly like Python code.

    result = do_something(azimuth, altitude)

## File input

    open "info.txt" as file_in for reading
    read name from file_in
    read age from file_in
    for each line in file_in
        print line
    close file_in

## File output

    open "stats.dat" as file_out for writing
    for each value in values
        write value to file_out
        write newline to file_out
    close file_out

## String manipulation

    response = response in uppercase
    words = split sentence on whitespace
    comma_position = find first comma in sentence

> [!NOTE]
> The more solution-focused and specific your pseudocode is, the more it will look like actual code, which is OK.  
> E.g., it's not helpful to find a different way to refer to list indexing when the code is clear enough.

## Exception handling

    try
        get number as integer
        print some_list[number]
    catch invalid number error
        print invalid number message
    catch index error
        print invalid index message

Don't worry about the exact values for your exception names; just make sure it's clear.

## Lists

    prices = empty list
    add price to prices
    prices[0] = 0.0
    if index < length of prices
        print prices[index]

Note how similar pseudocode for lists/arrays looks to real code – that's fine. We don't need to make it harder, just to try and be less like code.

## Dictionaries (a.k.a. maps or associative arrays)

    name_to_phone = empty dictionary
    name_to_phone[name] = number
    print name_to_phone[name]

    for each name in the keys of name_to_phone
        print name

    for each name:number in name_to_phone
        print name, number

## Classes

    class Person
        constructor(name, age, gender)
            instance.set_name(name)
            instance.set_age(age)
            instance.set_gender(gender)

        basic getters for name, age, gender

        basic setters for name, age

        method set_gender(gender)
            if gender in lowercase is not "male" or "female"
                gender = "female"
            instance.gender = gender

**Note:** get_name() etc. are so simple that it's only necessary to specify that they will exist
(e.g., **basic getters for name, age, gender** ), rather than writing pseudocode.


# Examples

## Example 1

Here's a complete example with Python code implementation.

### Pseudocode

    function main()
        get name
        while name is not blank
            get age
            if is_adult(age)
                print name is an adult
            else
                print name is a minor
            get name

    function is_adult(age)
        return age >= 18


### Python

```python
    def main():
        print("Welcome to the name & age program that brings happiness.")
        name = input("Enter your name (blank to quit): ")
        while name != "":
            age = int(input("Enter your age: "))
            if is_adult(age):
                print(name, "is an adult")
            else:
                print(name, "is a minor")
            name = input("Enter your name (blank to quit): ")

    def is_adult(age):
        return age >= 18

    main()
```

Some things to note:

- We do not include minor details like the welcome message and how to format the output strings.
- Obvious things like the need to call main to run the program and that age should be an integer are excluded. It's not wrong to include these, but they're mostly unnecessary.
- "while name is not blank" could be implemented in lots of different ways in different languages... this pseudocode clearly says what to do, not how to do it.
- It looks like simple code. Python looks a lot like good pseudocode.
- Very common "syntax" characters like brackets for functions are included, but not language-specific things like colons after else (that's only in some languages).

## Example 2

### Pseudocode

```
DISCOUNT_THRESHOLD = 5
ITEM_PRICE = 32.5
DISCOUNT_RATE = 0.1

get number_of_products
while number_of_products <= 0
    print error message
    get number_of_products
total = number_of_products * ITEM_PRICE
if number_of_products > DISCOUNT_THRESHOLD
    total -= total * DISCOUNT_RATE
print number_of_products, ITEM_PRICE, total
```

### Python

```python
DISCOUNT_THRESHOLD = 5
ITEM_PRICE = 32.5
DISCOUNT_RATE = 0.1

print(f"If you buy over {DISCOUNT_THRESHOLD} items, save {DISCOUNT_RATE * 100:.0f}%!")
number_of_products = int(input("Number of products: "))
while number_of_products <= 0:
    print("Invalid number")
    number_of_products = int(input("Number of products: "))
total = number_of_products * ITEM_PRICE
if number_of_products > DISCOUNT_THRESHOLD:
    total -= total * DISCOUNT_RATE
print(f"{number_of_products} x ${ITEM_PRICE:.2f} products = ${total:.2f}")
```

# DO NOT

Sometimes students write pseudocode that doesn't match our teaching. Perhaps they learned a different way in high school or they found something online... While pseudocode is not a fixed language, we require that students follow the teaching in this subject explicitly, and other styles of pseudocode are unacceptable.  

We could go through a list of many wrong things that you should not do, but here is an example to illustrate the point.  
Notice that we **do not** use CAPITALS, use extraneous lines like endif or endwhile (indenting handles that logic), or use verbose explanations for things like function calls.

## Bad

```
SET x to 0
WHILE x is less than 10
   increment x by 1
   PRINT x
ENDWHILE
call function calculate passing x and store result in y
PRINT y
```

## Good

```
x = 0
while x < 10
  x = x + 1
  print x
y = calculate(x)
print y
```

This document was developed by Trevor Andersen and Lindsay Ward, Discipline of IT, James Cook University.
