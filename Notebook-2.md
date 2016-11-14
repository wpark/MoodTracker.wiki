# Design notebook entry

## Last week's critique
* Based on the feedback I got, I came to the conclusion that it will be easier to use Python throughout, rather than using Scala for parsing and Python for the rest. After spending some time on researching, I came across a Python parsing package(https://pypi.python.org/pypi/parse#downloads) and I concluded that this package serves the purpose fit for my DSL after playing with it.

* As much as I want to make my DSL look like a natural language as much as possible, I have to consider how things can be parsed. So for now, I've made my DSL's syntax in a way that every component (when/what/where/rating/why) ends with a comma, but the line doesn't break with every component (so that it looks more like a natural language sentence). In addition, again since there are some limitations to using the parser package, the syntax requires users to specify `when` followed by `On` (`On Today`, instead of just "Today" like in a natural language). I am making it my stretch goal to make the `On` optional, so that the user could say "Today" or "Yesterday", but they could also say "On Monday" or "On Tuesday".

* To say more on the "when" component, I got feedback on how I might be able to let user simply say "On Thursday" and the `when` component would be automatically converted into a date object that refers to the previous Thursday. This would work by assigning a number of each day of the week and using the date/time class. Since I spent more time working on parsing than expected, I plan on trying to apply this feedback next week.

## Description
The main progress I made this week is parsing. Now, users can write a journal entry on the terminal so that it is taken in as the raw_input, which is parsed using a python parsing package (https://pypi.python.org/pypi/parse#downloads). After the trial and errors, playing around with the parsing package, I modified the syntax of my DSL slightly so that it is easier to be parsed.
Now, the order of when, what, why, where, rating in the entry matters. So users' input has to look like the following:

`On {when}, I felt {what}, because {why}, at {where}, rated {rating},`

Every component (for when, what, why, where, and rating) has to end with a comma, and the order of the components has to stay as the above. Whether the inputs are in upper case or lower case does not matter. 

Now, when the user inputs the following, for example,

`On Tuesday, I felt relaxed, because I didn't have much homework, at school, rated 7,`

the script successfully parses it and breaks it into components like below.

when: Tuesday

what: relaxed

why: I didn't have much homework

where: school

rating: 7

After extracting the components from user's input, a list called `entry_list` is made as `[what, why, where, rating]`. 
Then, when as the key and `entry_list` as the value will be added to a dictionary called `journal`, which is stored in a text file. This storing is done using Python's pickle module.

Next week, in addition to playing with the python graph package, I am going to work on a function that converts the input for `when` into a date object. As mentioned in the previous notebook, I want to let the user say things like "3 days ago" or "yesterday", and be able to store `when` as a date object. 


## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

* For now, I don't like that the syntax is made in a way that user's input of entry has to be in the order of when, what, why, where, and rating. I think it would be nicer if the user was able to say those things in any order they want. But so far, even after playing around with the parser package for a long time, I have not been able to make it happen. I am going to make it my stretch goal to let the user say things not in a particular order. 

* `rated` is followed by a rating of an integer number out of 10. However, I have not yet implemented it so that users get an error message when they don't put a digit as a rating. Again, it's due to the limitations of the parser. I am hoping to fix this issue some time soon. 

**What questions do you have for your critique partners? How can they best help
you?**

So far, I don't have any. 

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

In total, about 8 hours; I spent about 2.5 hours researching on how to parse in Python, about 5.5 hours on implementing the parser, changing the syntax of the DSL, and so on.