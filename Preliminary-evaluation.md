* Describe what you've done to evaluate your design. Have you tried it out on potential users? If so, what did you ask the users to do?

   For testing purposes, I tried to write multiple journal entries from a user's perspective. Also, my critique partners got to see a very simple prototype. I am planning to get more people to try using my DSL and give me some feedback. 

* What works well? What are you particularly pleased with?

   Users can input a string such as "3 days ago" and it will be automatically converted into a datetime object. 
   Also, now, the dictionary of entries is stored using pickle and loaded whenever needed successfully.  

* What could be improved? For example, how could the user's experience be better? How might your implementation be simpler or more cohesive?

   I believe the user experience can be vastly improved if the "where" component can be made optional, since not every entry needs to include a specific place. This way, users will have more expressibility. 
   In addition, it would be nice if the user could choose a background color for the graph. However, this feature does not seem to exist in the free Python graph libraries.
   Lastly, some helpful error messages need to be written. For example, I want an error message that says a rating has to be a digit when the user accidentally inputs other types of string in the place of a rating. I would also like an error message that nudges users to check the spelling of the different components of an entry (on, I felt, because, at, rated,)

* Re-visit your evaluation plan from the beginning of the project. Which tools have you used to evaluate the quality of your design? What have you learned from these evaluations? Have you made any significant changes as a result of these tools, the critiques, or user tests?
  
  As a result of user testing done by my critique partners, I have decided to make the "where" component optional. I also got a feedback that, even though most parts of my DSL seem like natural languages, the fact that users have to specify when followed by "on" is awkward; For example, `on Tuesday` sounds fine, but not `on Today` or `on 3 days ago`. 
  I also conducted self-user testing for the evaluation purpose. From this, I learned that it is quite tiresome that I am asked to enter a journal entry every time I run the script for DSL, even when I just want to see the previously written entries. So I am planning to have the script, when run, ask the user what they want to do (write an entry, viewing previous entries as a list, or viewing the trend of their moods in a graph).

* Where did you run into trouble and why? For example, did you come up with some syntax that you found difficult to implement, given your host language choice? Did you want to support multiple features, but you had trouble getting them to play well together?

 1. I am experiencing difficulty trying to sort the dictionary in a chronological order. As of now, the dictionary has datetime objects as keys and lists of other components as its values and arranged in a random order, not even in the order in which the entries were entered. I am struggling trying to understand what's going on behind this. 
 2. Because of the limitations of the parser package I am using, I am having a hard time trying to figure out how to make the "where" component optional. 
 3. It turns out that the python graph library I was planning to use previously (plotly) does not offer certain features for free (ex. different colors in a graph). Furthermore, it requires an API key and a password, which may get in the way if multiple users start using the DSL. So now I am trying out another graph library that is entirely for free, which is not that visually satisfying.

* What's left to accomplish before the end of the project?
 1. Sorting the dictionary in chronological order
 2. Allowing users to choose a specific color for each bar of the graph that corresponds to a specific date
 3. Final user interface built in such a way that users have an option of just entering a journal entry without having to generate a graph every time they write an entry.
 4. Error messages  

