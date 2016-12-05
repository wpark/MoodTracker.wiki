# Design notebook entry

## Last week's critique
* Last week's critique partner got me to think of sorting the dictionary after all entires have been added vs. having each entry placed in the correct spot as each one is added. Till I find a more effective way, for now, I have the dictionary get sorted after every time a new entry is written, in the form of Python collections' OrderedDict.

* So far, I have had one person test-use the DSL and got a feedback that the syntax is pretty intuitive and the only thing that they wish was for some of the components to be optional. 

* As suggested, I have prioritized generated error messages. So I have implemented error handling for wrong formats of the entered "when" component and wrong character(s) for a specific color of a bar. And, I am left to implement error handling for when the input for "rating" component is non-digit. 

## Description
* One of the major components of my DSL I implemented this week is the part that creates a graph from the set of recorded journal entries. To do so, I used a Python graph library, matplotlib, which doesn't require an API. The users can specify a color for each corresponding bar by characters ('b'-blue, 'g'-green, 'r'-red, 'c'-cyan, 'm'-magenta, 'y'-yellow, 'k'-black, 'w'-white, 'nc' - no color). In addition to the previously existing components (when, what, why, rating), now the user adds `,color {character(s) for color}`. One thing to note is that the syntax of the DSL is made in such a way that the color component is not optional; the user has to set is as `nc` for "no color". 
Below is an example graph generated from 6 previously written journal entries; The y-axis is for the numbers of the rating. Four of them have different colors as specified in the user's entries and two of them have the default color, honey dew, as the user entered 'nc' for "no color". 

![](https://github.com/wpark/MoodTracker/blob/master/sample.png)

* Additionally, I removed the 'where' component, since I got the feedback that it was a little unnecessary. Now, the syntax of the DSL looks like `On {when}, I felt {what}, because {why}, rated {number for rating}, color {character(s) for color}`. 

* The dictionary of journal entries is successfully sorted in the increasing order of dates.

* I also implemented the error handling part for wrong format of dates and wrong characters for color. I plan to implement, next week, the error handling for when the user has entered non-digits for rating. 

* The user can say `On today`, `On yesterday`, `On previous day`, `On the day before yesterday` and the input string will be automatically converted into a corresponding Python datetime object. Furthermore, there are different available date formats that the user can use: For example, `On Nov 8`, `On November 8`, `On 11/8`, `On 11-8`, `On 2016/11/8`, `On 2016-11-8`, `On 11/8/2016`, `On 11-8-2016`. They also have an option of saying {n} days ago, where n is an integer between 1 and 30. 

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I don't have any design decision to make now, since everything is definite and most of the features of the DSL are already implemented. Below is a list of features/parts of the DSL that are yet to be implemented.
* Checking if the rating that the user entered is a number and displaying a helpful error message.

* When the user first opens up the interface to use the DSL, they are going to be prompted with 3 choices: entering a journal, seeing the trends of their mood from a bar graph generated from their previously written journal entries, checking the history of their journal entries in a list mode.

* Stretch goals: Scatter graph or other type of graph, letting the user write `On this Thursday`, for example, and having the string input be automatically converted into a datetime object that corresponds to the most recent Thursday, Having the `where` component optional (For now, I have gotten rid of this component completely). 

**What questions do you have for your critique partners? How can they best help
you?**

I don't have any questions for my critique partners for now. 

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I spent about 17.5 hours in total on debugging and implementation, in addition to writing this notebook entry and classes. 
