Critique by: Anna

Overall, it seems like you're on a good track with creating an intermediate representation 
for your language. However, I'm also wondering how it'll work to bridge the gap between 
parsing in Scala and creating the output in Python. I'm wondering if a more efficient 
solution would be to use a parser generator, but from our class discussion it seems like 
we're all a little unsure of how to use a parser generator and its limitations. It might 
be worth doing a little more research on parser generators for Python and maybe looking 
at past projects implemented in Python!

In terms of the current syntax, I'd say the comma isn't necessary at the end of each line 
because the line breaks already act as pauses. "On Today" sounds a little awkward, so I 
wonder if you could make the "on" optional (i.e. the user could say "Today" or "Yesterday", 
but they could also say "On Monday" or "On Tuesday"). I'm not quite sure how much harder 
this would be to parse though. On the other hand, I'd say that keeping the period at the 
end of each entry makes it more like a natural language and seems like a clear way for the 
user to indicate that the entry is complete.

One specific thing we discussed in class was how you might be able to store entry dates if 
the user simply said something like "On Thursday", and we assume they are referring to the 
previous Thursday. One idea was assigning a number to each day of the week in your 
intermediate representation (i.e. Monday=1, Tuesday=2, etc.). Then, using the date/time 
class, you can find out the current day of the week and subtract it from the day the user 
inputted. For example, if the user said "On Monday" and the current day was Thursday, you 
would calculate (Thursday - Monday) = (4 - 1) = 3. Then you would know that the entry date 
would be 3 days prior to the current date. It would be a little funky with a situation 
where the user said "On Thursday" and the current day was Monday, because then you would 
have to calculate 7 - (Monday - Thursday) = 7 - |(1 - 4)| = 4. There is probably a more 
clever/concise way to do this, but I'm not sure what kinds of methods/data are available. 
It might turn out that there are methods in Python's date/time class or calendar data that 
you could import that would make this a lot simpler. 