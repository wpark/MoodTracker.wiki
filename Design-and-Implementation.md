# Language design and implementation overview

## Language design
My DSL will really look like natural language on the user end.

An example would be:

`On Today,` 

 `I felt really stressed out,`

 `because I had too much work,`

 `at school`

When actually using natural language, people would say just "today", instead of `on today`. However, in this DSL,  users are to specify when following "on", what following "I felt", why following "because", and where following "at". 
I have not yet decided whether I should make the user put a comma after each on, I felt, because, or at.  
As of now, users can say in `3 days ago` and the intermediate part of the language will automatically convert it into a date object. My stretch goal is to allow users to say "On Thursday" to mark a Thursday of the current week. 

In addition to the statements following the natural-language-like rules, users will be able to say `rating:` followed by an integer indicating how good or bad their overall mood was of the day. 1 will be the lowest, representing users' stress, sadness, etc., and 10 will be the maximum. 

Based on the feedback I got last week, I now plan on creating error messages, just in case users misspell; Something like "Please check if you spelled "on", "I felt", "because", and "at" correctly. 

## Example computations
There's going to be the list mode, where the user can see all the data they've ever inputted, and the graph mode.

If they've inputted the following,

`On Today,` 

 `I felt really stressed out,`

 `because I had too much work,`

 `at school.`
 
 `rating: 3`



`On Tuesday,` 

 `I felt happy,`

 `because I got to see my family,`

 `at home.`

 `rating: 8`

The list view will show the follwing:

* When: Tuesday, Nov 1st 2016
* What: Happy
* Why: I got to see my family
* Where: home
* Rating: 8


* When: Sunday, Nov 6th 2016
* What: Really stressed out
* Why: I had too much work
* Where: School
* Rating: 3

I haven't got to create a graph yet.

## Language implementation
My DSL is going to be an external one, as it will be parsed independently, looking nothing like the host language (Python or/and Scala). The users will be able to write and interact in this DSL on the terminal. 

My original plan was to write the intermediate part and the part that creates graphs in Python, and the parser in Scala, because there are really visually satisfying graph libraries in Python whereas there are parser combinators in Scala that are easy to use. However, I'm not fully sure how to bridge those two together, I plan on parsing in Python as well for now. And if I can't find good parser combinators in Python, I'll switch to Scala. 






