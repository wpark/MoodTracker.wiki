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



## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
