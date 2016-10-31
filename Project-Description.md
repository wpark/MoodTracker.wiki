# Project description

## Motivation
- I was initially planning to implement the DSL that would generate coloring pages from existing image files, but it felt more of an application than a language. So I've decided to go for another DSL idea, which is MoodTracker, which users will use to log a simple entry describing their overall mood of a day, rate the mood, and create a graph with the ratings as data points. 

## Language domain
- In five words, simple logging of daily moods.
- Using the DSL, users will be able to log a simple entry describing their overall mood of a day, rate the mood, and create a graph with the daily ratings as data points. The simple entry will consist of the when, what, why, and where components. Not all components have to be used. 

## Language design
- This DSL will have natural-language like rules. In the entry, when the user specifies the date, it has to come after "On "; What they felt comes after "I felt "; Why comes after "because "; and if applicable, where comes after "at ". After they enter this log using this syntax, they will also be able to, under some defined rules (TBD), rate the overall mood, and change the global settings and the specific data points settings. 
-nGlobal Settings are the ones that apply to the whole graph that has accumulated ratings as data points), which include the background color and type of graphs (bar, pie, scatter). And Specific Data Point Settings include bar color and data point color. 
- The user will have an option of viewing the moods in the list mode or in the graph mode.
- Below may help you understand what the rules would look like and the three different parts of my DSL. 
![](https://github.com/wpark/MoodTracker/blob/master/IMG_2161.JPG)



