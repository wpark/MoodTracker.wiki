# Design notebook entry

## Last week's critique
 * I got a feedback that making the "where" component optional would add to the DSL's expressibility. Because I had to spend too much time on debugging and implementing the functions that convert a string into a datetime object, I didn't get to try out my critique partner's suggestion as to how one might do this. However, I've gone through the documentation of the parser package again and done some research about the Python regular expressions, which turned out to be a little unfruitful. 
 * I also got a feedback that user having to use a comma after every component might not be the best, but it's simple enough that I should just make sure to inform the user beforehand about this limitation. I am planning to write a useful error message that pops up when users accidentally forget to put commas between different components. 

## Description
This week, I spent a lot of time researching on Python's datetime and how to convert certain strings into datetime objects. The implemented function, `convertDate`, takes in a string. First, it tries to match the input string to "today", "yesterday" or "previous day" , then "n days ago", then finally see if it matches one of the standard date formats such as an abbreviated month followed by a decimal date without or with year or a decimal month and a date followed or following a year. 
Below are the outputs for different strings for dates. 

    >>> parseDate.convertDate("today")
    datetime.date(2016, 11, 21)
    >>> parseDate.convertDate("yesterday")
    datetime.date(2016, 11, 20)
    >>> parseDate.convertDate("3 days ago")
    datetime.date(2016, 11, 18)
    >>> parseDate.convertDate("5 days ago")
    datetime.date(2016, 11, 16)
    >>> parseDate.convertDate("previous day")
    datetime.date(2016, 11, 20)
    >>> parseDate.convertDate("Nov 20")
    datetime.date(2016, 11, 20)
    >>> parseDate.convertDate("November 20")
    datetime.date(2016, 11, 20)
    >>> parseDate.convertDate("2016 11 20")
    datetime.date(2016, 11, 20)
    >>> parseDate.convertDate("11 20 2016")
    datetime.date(2016, 11, 20)

Another major part of the DSL I worked on this week was pickling the dictionary of datetimes as the keys and lists of other components as the values. First, I couldn't get the entry to be stored in the dictionary unless there already exists a text file where the entry's going to be. So now, my script is written in such a way that it checks if the text file already exists, and if it doesn't, it makes a new one storing an empty dictionary first. It's handled by `except IOError`. Also, before I was experiencing difficulties because pickle would load only parts of the dictionary, instead of the entire dictionary, whenever I try to call the keys and values already stored in the dictionary. So now, I have the dictionary be updated till it reaches the end of the file (EOFError).

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

 * Even after a great amount of researching and playing around with the parser package, I am still struggling trying to make the "where" component optional. Next week, I am planning to try applying the regular expressions in addition to using the parser package. 
 * I am yet to have the dictionary successfully sorted in a chronological order.
 * To allow the user more expressibility, I want to let them skip a few spaces such as "3days ago" to mean "3 days ago". But for now, the limitations of regular expressions require users to correctly use spaces.
 * Lastly, I will have to work on writing useful error messages as well. 

**What questions do you have for your critique partners? How can they best help
you?**

 I don't have any questions for now. 

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
 
I spent about 10.5 hours in total; 2 hours researching on the parser package and pickle and 8.5 hours on debugging and implementation.
