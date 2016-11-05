# Language design and implementation overview

## Language design

## Example computations

## Language implementation
I've started implementing the intermediate part of the language, between parsing and creating graphs. 
There's a class calls Entry. It has the default constructor, entry_list, a list made of values of what, why, where, and rating. It also constructs date by converting the date string into a date object. I am hoping that users can even say things such as "3 days ago" or "Thursday", and the intermediate part will convert them into date objects. 

