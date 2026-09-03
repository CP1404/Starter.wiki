This is the style guide for Python programming in IT@JCU, particularly the subjects CP1401 and CP1404 - Programming 1 and 2. It is based on the starting point of [Python's official PEP 8 standard](https://www.python.org/dev/peps/pep-0008)

Here's how you should think about this.  
Most software companies and open-source projects have style guides that their developers are required to follow. If you were to get a job writing Ruby code for AirBnB, you would be expected to follow [AirBnB's style guide](https://github.com/airbnb/ruby). You might work on open-source project Home Assistant in your spare time, and you'd need to follow the [Home Assistant style guide](https://developers.home-assistant.io/docs/development_guidelines/). If you didn't follow their guide, your contributions would be rejected until your code was compliant. Then, you might get a promotion and work at Google, where... they have [their own style guides](https://google.github.io/styleguide/).  
Since you will need to learn to follow a style guide in your professional career, we help you build this skill in CP1401 and CP1404. This is our style guide and you are required to follow it.

# Identifier Naming

The main guideline for good identifier naming is that **100% of the identifiers in a program should be meaningful**.  
Variable names, function names, class names, constants...  
Choosing good names is surprisingly important!  
Poor names commonly lead to errors.  
Good names save time reading and fixing code.  
Good naming is also a good habit and attitude to get into for increased code quality.

## Conventions for Python names

- `variable_name`, `function_name` (known as snake_case or lowercase_with_underscores)
- `ClassName` (known as PascalCase or CapWords or upper CamelCase)
- `CONSTANT_NAME` (all CAPS with underscores)
- `module_name` or `modulename` depending on readability - use the `_` to separate words especially if leaving it out is confusing ("denisland" could be "den_island" or "denis_land")

Following these conventions means any Python programmer reading your code knows when they see a name like `THIS_THING` it must be a constant, and `ThisThing` must be a class. If they see `ThisThing = 3`, that's just wrong... confusing... takes more work to read and see what's different/wrong.

## Best-practice suggestions:
- Use words from the **problem domain**. If the question/problem uses a term like "tax rate", then `tax_rate` is probably a good variable name. If the problem states that you need to determine a grade, then `determine_grade` would probably be a good choice for a function.
- Don't use abbreviations (What is `atm`?). `item_num` is not acceptable for "item number"; `num_items` is harder to understand and sounds silly compared to `number_of_items`. Saving a few characters by abbreviation is not a goal; clarity and readability are goals.
- Sometimes a small word can be left out; sometimes leaving it in makes a name more readable; the extra text is not a problem. `distance_in_miles` is better than `distance_miles` because it sounds better when you read it and think about it. `calculate_average()` is good; `calculate_the_average()` is unnecessary; the extra 'the' doesn't help.
- Avoid names that imply something that isn't true (including: don't reuse names for different things); avoid "disinformation" and inconsistency. E.g., if you use the word "get" to mean "get from input", e.g. `age = get_age()` then don't _also_ use it to mean the thing you got, `get_name = "Monty"` or use the same verb to mean something else, like `bmi = get_bmi(height, weight)` (this should be more like `bmi = calculate_bmi(height, weight)` since we're not "getting").
- Use pronounceable names (`modymdhms`?)
- Avoid mental mapping (a = number, b = total). If an identifier name needs a comment to explain it, just improve the name.
- Make meaningful distinctions (`account`, `account_data`, `account_details`, `account_info` - what's the difference?)
- If you have similar concepts, you need to differentiate these. E.g., if you only had one kind of discount, then `discount` would be an OK variable name, but if you had two, you need to differentiate between the `discount_rate` and the `discount_amount`. Don't name one generally (e.g., `tax`) and the other specifically (e.g., `tax_rate`).
- Use **nouns for variables** and **verbs for functions**. E.g., `age = get_age()` (`noun = verb()`). `get_result = result()` is confusing.
- Use the phrase "This function will..." to help you name functions, e.g., "This function will determine_status()" is a valid sentence, but "This function will status()" is not. 
- Use the phrase "This variable stores..." to help you name variables, e.g., "This variable stores a `name`" is a valid sentence, but "This variable stores a `get_name`" is not.
- Use plurals for collections like lists and avoid plurals for singular values. `for child in children` or `for name in names` works, but if we read `names = "Monty"` or `name = ["Monty", "Python"]`, that's confusing. 
- If you iterate over a collection, the naming should usually match the pattern: `for singular in plural`. If you find yourself writing something that doesn't match the pattern, there is likely a problem. `for i in names` cannot be correct. Either `names` is not an iterable collection of strings, or `i` is a very misleading name for a name.
- `number_of_` is a good common prefix for variables that represent a number of something. Don't use plurals, like `people`, to store singular values. The "number of people" variable would be better as `number_of_people`. It's unambiguous and no, it's not too long.
- Boolean variables and functions should be named so conditions are readable and usually start with `is_` or `has_` or similar. E.g., `if is_winner:` is readable, but `if status:` is not.
- A good way to name dictionaries (aka maps) is the `key_to_value` pattern, e.g., `name_to_phone` or `level_to_reward` (using something like `phones` or `levels` here would imply they are lists/sets/tuples/etc. not dictionaries).
- There are some commonly-used names that you should avoid using for anything else. E.g., `i` is usually an index for a list or similar. `for i in range(n)` makes sense; `for i in children` does not.
- Never use built-in names like `min`, `sum`, `print`, etc. for your own names as this will override the existing names and prevent you from using them. It's also confusing to the reader. This also goes for module names - don't use `os.py` or `random.py` or other names that are existing Python modules.
- Do not include a variable's type in its name (known as "systems Hungarian notation"). E.g., don't use `name_list` (just `names`) or `str_name` (just `name`).
- Avoid ambiguous names, including `check`. What does "check" mean? To get something valid? To check an existing value is valid (then it should sound Boolean)? To keep getting something until it's valid? To...? 

### Single-character names?

In general, we like readable unambiguous names like `number_of_stars` and avoid abbreviations.  
When there are "world standard" abbreviations like `i` for index, `n` for the number of elements in a set, or `x` for an x-axis coordinate, we're OK with those provided that they suit the context of the program. Since these single-character names have been used in mathematics for hundreds of years, we can safely assume that most readers will understand them.  
<img src="https://github.com/CP1404/Starter/blob/master/images/summation_n_i_x.svg" alt="Mathematics summation showing i, n, x" height="100" style="float:right">  
But this is not licence to use terse names!  
Using `a` for age or `x` for number of chickens is not OK.  
It's not about blindly following arbitrary rules, but about learning what will work well for an appropriate audience.  
If in doubt, choose the more descriptive name.

### Our word choices

Let's decide on some standards for use within CP1401 and CP1404 (and hopefully other IT@JCU subjects).  
These are not world or PEP8 standards, but they are **our** style. Follow these standards like you would the internal style guide of the company you work for as a programmer.

* `get` - to get input from the user. `get name` (pseudocode), `get_valid_number()`...
* `calculate` - to perform calculations. `calculate_average()`, `calculate_bmi()`...
* `determine` - to determine something without calculating (usually with a series of if decisions). `determine_result()`, `determine_penalty()`...
* `number_of_x` - to store an integer count of something. `number_of_people`, `number_of_rows`...

# Commenting

Commenting is a standard practice done by professionals; it's not just to make the markers happy, or something only for beginners.  
Comments are to help humans read your code - these should be simple and helpful, written for someone about your own level of understanding.  
As always, we follow the [official PEP8 Python styles for comments](https://peps.python.org/pep-0008/#comments). Here are some further tips and expectations.  

Comments as documentation are expected. Tools like `flake8` and `pylint` will complain about missing docstrings. We aim to follow best practice and document code completely. If you run testing or coverage tools on undocumented code, the tests will fail.  
Many open source projects require that testing and linting tools pass. So, if your code is not commented properly, you won't be able to submit your code, even if it runs properly.

## Do

* Add comments for anything that you think would likely be difficult to understand when you or someone else (of about your level) reads it later. Imagine yourself 6 months from now. Comments can help you understand the intent of your code quickly.  
This is not a substitute for writing good clean code with meaningful variable names. If improving your names means you don't need comments, then do that!  
Consider the following examples and decide which is easier to understand:

```python3
# Calculate area of circle by multiplying radius (user_float) by 2 * PI
result = 2 * constant * user_float

# or

area = 2 * math.pi * radius

# or

area = calculate_circle_area(radius)
```

* Comments can help you understand values or units of measurement if the variable name does not otherwise need to specify these.

```python3
TAX_RATE = 0.14  # 14 %
COST_PER_UNIT = 0.42  # 42 cents

air_pollution = read_air_pollution()  # Stored as parts per million (ppm)

# Include 0.5% margin when determining pass
if score >= 49.5:
    print("Pass")
```

* Write comments in the *imperative mood* starting with a capital (same as commit messages). E.g., `# Calculate chance of rain` not `# Calculates chance of rain`.  

* Remove old commented-out code when you're finished with it.

* Put # block comments **above** the code they refer to, with the same level of indenting.  

* Inline (end-of-line) comments are only acceptable if they are short and and don't extend off to the right too far - put them above the line if they do. Again, it's about readability. Horizontal scrolling is not good. [PEP8](https://peps.python.org/pep-0008/#inline-comments) says, "Use inline comments sparingly."

* Write function comments at a general level. E.g., a function docstring that says how `main` will use that function is not appropriate. What if we want to use the function in a different way?

* Comments about expected data or content outside your code, including library or API calls, can be helpful.   
E.g., if you load a file, the contents and format of that file are not in the code, but the reader needs to understand. A comment about the format or explanation of how you're processing data can be helpful.  
Good examples:

```python3
    column += 4  # Skip to next subject (4 pieces of data per assessment)

    def reduce_data_to_days(data):
        """Reduce all data to list of one aggregate entry per day."""
        # data elements look like: [date, total_output, power, time]
        day_data = []
        current_date, total_output, peak_power, peak_time = data[0]

    def print_for_pvoutput(day_data):
        """Print output from nested list in pvoutput.org CSV format."""
        # CSV sample data and format:
        # 2011-05-27,13.836,,,2700,11:05
        # date(yyyy-mm-dd),output(kwh),,,peak_power(w),time(HH:mm)
        for single_day_data in day_data:
            print("{},{},,,{},{}".format(*single_day_data))
```

Notice the following comment again. It explains **why** we are adding 4 to `column`.  
A poor comment here would be something like `# Add 4 to column` or `# increment da column variable bro`  

```python3
    column += 4  # Skip to next subject (4 pieces of data per assessment)
```



* For larger programs and functions, comments can be like section headings. E.g., 

```python3
    # Make Slack API connection
    ssl_context = ssl.create_default_context()
    ssl_context.verify_mode = ssl.CERT_NONE
    client = WebClient(token=SLACK_AUTH_TOKEN, ssl=ssl_context)

    # Enable rate-limited error retries (https://slack.dev/python-slack-sdk/web/index.html#retryhandler)
    rate_limit_handler = RateLimitErrorRetryHandler(max_retry_count=1)
    client.retry_handlers.append(rate_limit_handler)

    # Get all students and subjects they do
    student_details, all_subjects = get_student_data(STUDENT_FILE)
```

### Example Docstrings

Sometimes it can be hard to write good docstrings for very simple functions because they just say what the function name says. This is fine, but see if you can add something helpful beyond repeating the function name.  
Here are some examples of good docstrings for common types of functions. 

"Determine if" is good wording for Boolean-returning functions.

```python3
def __lt__(self, other):
    """Determine if this Guitar is considered less than the other object based on year (older is less than younger)."""
    return self.year < other.year
```

## Don't

* `"This function will..."` or similar is always redundant. 
Instead of: `This function calculates the area of a circle`, write `Calculate area of a circle.`

* Avoid "noise" comments. Don't include comments unless they are helpful.  
Don't add comments that are completely obvious. These are considered "noise" because they make your code _harder_ to read. You're not writing a tutorial. E.g., `# initialise variables`, `# import modules`... say nothing useful.
If your code has good names and is well-structured, then these sorts of comments don't help.
Consider the following example. What does the comment add that's not already said by the code?... Nothing. 
```python3
# Open 'places.csv' file for reading
input_file = open('places.csv', 'r')
```

* Don't create *maintenance burdens* with your comments. The above example has the filename in the code, so you'd have to change *both* the code *and* the comment if the filename changed.

* Don't format comments in aligned blocks as this is a maintenance burden. Auto-formatting like PyCharm offers will change this, so you'll have to fix it again... and again. E.g., don't do this:

```
code       # Comment
more code  # More comments
```

# Code Choices

This Style Guide is mostly focused on naming, commenting, and similar, but you should also take note that we expect you to **"do what we teach"** and its partner, **"do not do what we do not teach"**. This will apply in many ways, but here are some, based on the things we've seen students do... that they should not do.

Use list comprehensions, not `lambda`. 
See [the official Python tutorial](https://docs.python.org/2/tutorial/datastructures.html#list-comprehensions) that includes:  

`squares = [x ** 2 for x in range(10)]`
This is also equivalent to `squares = map(lambda x: x ** 2, range(10))`, but it’s more concise and readable. 

We prefer "more concise and readable" and so should you.

Similarly, we teach the use of `itemgetter` and `attrgetter` for sorting lists of sequences and lists of objects respectively. You _could_ use `lambda` for this, but it would be slower and less readable. Do not do what you find on random Internet or AI-based searches... do what we teach. Usually, what we teach has been chosen instead of these other things because it's better.  
In this example, we know that `itemgetter` is more efficient (faster) than `lambda` and it's easier to read and write.

# References

In IT@JCU, we follow the official standards and conventions. Here are some useful references for Python style conventions, as expected in our subjects.  

Where we refer to other style guides or conventions, these are for useful reference and comparison. Anything prescribed by other standards are not necessarily applicable to us. (PEP = Python Enhancement Proposal)

* [PEP 8 – Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008) - The main standard style guide for Python
* [PEP 257 for docstrings](https://www.python.org/dev/peps/pep-0257)
* [This VisualGit page is a useful collection of naming conventions in some detail](https://visualgit.readthedocs.io/en/latest/pages/naming_convention.html)

## Google Python Style Guide

[Google's Python Style Guide](https://google.github.io/styleguide/pyguide.html) is great and has some useful explanations. While we do not follow everything it prescribes, here are some highlights that help us understand some of the "why" or reasons for style conventions.

- "Optimise for readability, not conciseness." - [Comprehensions](https://google.github.io/styleguide/pyguide.html#274-decision)

- "Use default iterators and operators for types that support them, like lists, dictionaries, and files." E.g., `for line in file` [Iterators](https://google.github.io/styleguide/pyguide.html#28-default-iterators-and-operators)

- "Conditional expressions (sometimes called a 'ternary operator') are okay to use for simple cases. Each portion must fit on one line: true-expression, if-expression, else-expression. Use a complete if statement when things get more complicated." - [Conditional expressions](https://google.github.io/styleguide/pyguide.html#211-conditional-expressions)

- "Use the 'implicit' false if at all possible, e.g., `if values` instead of `if values != []` - [True/False evaluations](https://google.github.io/styleguide/pyguide.html#214-truefalse-evaluations)

- "The final place to have comments is in tricky parts of the code. If you’re going to have to explain it at the next code review, you should comment it now. Complicated operations get a few lines of comments before the operations commence. Non-obvious ones get comments at the end of the line.
Comments should be as readable as narrative text, with proper capitalisation and punctuation. In many cases, complete sentences are more readable than sentence fragments." - [Comments](https://google.github.io/styleguide/pyguide.html#385-block-and-inline-comments)

- "Function names, variable names, and filenames should be descriptive; avoid abbreviation. In particular, do not use abbreviations that are ambiguous or unfamiliar to readers outside your project, and do not abbreviate by deleting letters within a word." - [Naming](https://google.github.io/styleguide/pyguide.html#316-naming)
