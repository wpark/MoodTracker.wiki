# Design notebook entry

## Last week's critique

**TODO:** Fill in this part with a summary and reflection on the critque you
received for last week's work. Answer questions such as:  How, specifically, did
the feedback help improve the project? Did the feedback point out or offer
something you hadn't considered? Did it help you make a design decision? Was it 
helpful in addressing the most pressing issues in your project? How will you
incorporate the feedback into your work? Will you change something about the 
design, implementation, or evaluation as a result?

My original plan was to write the intermediate part and the part that creates graphs in Python, and the parser in Scala, because there are really visually satisfying graph libraries in Python whereas there are parser combinators in Scala that are easy to use. However, last week, I got the feedback that it might be hard to bridge the two languages together. So now I plan on parsing in Python as well for now. And if I can't find good parser combinators in Python, I'll switch to Scala. 

Additionally, based on the feedback I got last week, I now plan on creating error messages, just in case users misspell; Something like "Please check if you spelled "on", "I felt", "because", and "at" correctly. 

## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

I've started implementing the intermediate part of the language, between parsing and creating graphs. 
There's a class calls Entry. It has the default constructor, entry_list, a list made of values of what, why, where, and rating. It also constructs date by converting the date SI into a date object. 

My code has been committed on GitHub as the file named "intermediate.py". I haven't completed the function, day(date_string) under the class Entry, which is supposed to return a date object, when given strings such as "3 days ago" and "yesterday". 


## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I'm not sure yet if I should require users to put a period at the end of each entry.
I am thinking that it might be confusing if it's required, because users are probably going to put periods when having a lot of sentences, especially the statements following "because" or "I felt". 

Also, I am yet to decide the length of each statement following "on", "I felt", "because", and "at".

**What questions do you have for your critique partners? How can they best help
you?**

I would appreciate it if my critique partner can tell me if there's something that I should change about the current syntax that looks like natural languages and a comma after each statement following "on", "I felt", "because", and "at".

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
I spent about 2 hours, playing with the Python graph library (plot.ly/python/), about 6 hours writing the code for the intermediate part of the DSL (mainly class Entry in intermediate.py), and about an hour researching Python parser combinators. 
