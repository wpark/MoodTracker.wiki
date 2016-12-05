# Design notebook entry

## Last week's critique

## Description
* One of the major components of my DSL I implemented this week is the part that creates a graph from the set of recorded journal entries. Below is an example graph generated from 6 previously written journal entries; The y-axis is for the numbers of the rating. Four of them have different colors as specified in the user's entries and two of them have the default color, honey dew, as the user entered 'nc' for "no color". The users specify the colors by characters ('b'-blue, 'g'-green, 'r'-red, 'c'-cyan, 'm'-magenta, 'y'-yellow, 'k'-black, 'w'-white, 'nc' - no color). In addition to the previously existing components (when, what, why, rating), now the user adds `,color {character(s) for color}`.

![](https://github.com/wpark/MoodTracker/blob/master/sample.png)

*Additionally, I removed the 'where' component, since I got the feedback that it was a little unnecessary.

* The major components of my DSL I have implemented this week include the part that creates a graph from the recorded journal entries, having a dictionary of journal entries sorted in the increasing order of dates, adding a component in an entry that specifies a color for each bar in the graph, and error handling of wrong format of dates and characters for colors. 





## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
