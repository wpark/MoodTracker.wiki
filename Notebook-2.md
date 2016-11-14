# Design notebook entry

## Last week's critique

**TODO:** Fill in this part with a summary and reflection on the critque you
received for last week's work. Answer questions such as:  How, specifically, did
the feedback help improve the project? Did the feedback point out or offer
something you hadn't considered? Did it help you make a design decision? Was it 
helpful in addressing the most pressing issues in your project? How will you
incorporate the feedback into your work? Will you change something about the 
design, implementation, or evaluation as a result?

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

**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
