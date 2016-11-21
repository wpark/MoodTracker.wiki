* Describe what you've done to evaluate your design. Have you tried it out on potential users? If so, what did you ask the users to do?

* What works well? What are you particularly pleased with?

   Users can input a string such as "3 days ago" and it will be automatically converted into a datetime object. 
   Also, now, the dictionary of entries is stored using pickle and loaded whenever needed successfully.  

* What could be improved? For example, how could the user's experience be better? How might your implementation be simpler or more cohesive?

   I believe the user experience can be vastly improved if the "where" component can be made optional, since not every entry needs to include a specific place. This way, users will have more expressibility. 
   In addition, it would be nice if the user could choose a background color for the graph. However, this feature does not seem to exist in the free Python graph libraries.

* Re-visit your evaluation plan from the beginning of the project. Which tools have you used to evaluate the quality of your design? What have you learned from these evaluations? Have you made any significant changes as a result of these tools, the critiques, or user tests?

* Where did you run into trouble and why? For example, did you come up with some syntax that you found difficult to implement, given your host language choice? Did you want to support multiple features, but you had trouble getting them to play well together?

* What's left to accomplish before the end of the project?
 1. Sorting the dictionary in chronological order
 2. Allowing users to choose a specific color for each bar of the graph that corresponds to a specific date
 3. Final user interface built in such a way that users have an option of just entering a journal entry without having to generate a graph every time they write an entry.
 4. Error messages  

