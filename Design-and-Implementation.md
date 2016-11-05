# Language design and implementation overview

## Language design
My DSL will really look like natural language on the user end.

An example would be:
`On Today, 
 I felt really stressed out,
 because I had too much work,
 at school`

When actually using natural language, people would say just today, instead of "on today", 
but in this DSL, the user can specify when following "on", what following "I felt", why following "because", and where following "at". I have not yet decided whether I should make the user put a comma after  


## Example computations

## Language implementation
I've started implementing the intermediate part of the language, between parsing and creating graphs. 
There's a class calls Entry. It has the default constructor, entry_list, a list made of values of what, why, where, and rating. It also constructs date by converting the date string into a date object. I am hoping that users can even say things such as "3 days ago" or "Thursday", and the intermediate part will convert them into date objects. 

