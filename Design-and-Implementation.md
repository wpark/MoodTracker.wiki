# Language design and implementation overview

## Language design
My DSL will really look like natural language on the user end.

An example would be:

`On Today, 

 I felt really stressed out,

 because I had too much work,

 at school`

When actually using natural language, people would say just "today", instead of "on today". However, in this DSL,  users are to specify when following "on", what following "I felt", why following "because", and where following "at". 
I have not yet decided whether I should make the user put a comma after each on, I felt, because, or at.  
As of now, users can say `On 3 days ago` and the intermediate part of the langauge will automatically convert it into a date object. My stretch goal is to allow users to say "On Thursday" to mark a Thursday of the current week. 

## Example computations

## Language implementation
I've started implementing the intermediate part of the language, between parsing and creating graphs. 
There's a class calls Entry. It has the default constructor, entry_list, a list made of values of what, why, where, and rating. It also constructs date by converting the date string into a date object. 

Based on the feedback I got last week, I now plan on creating error messages, just in case users misspell; Something like "Please check if you speled on, I felt, because, and at correctly. 

