Name: Woky (Won Kyoung) Park

MoodTracker is a Domain-Specific Language that users, even without any programming background, can use to track their moods easily by logging simple journal entries, in which they describe their overall mood of the day (what), the reason behind it (why), rate the mood (rating), and choose a color for the specific bar that corresponds to the entry in the bar graph (color), in addition to specifying the date that corresponds to the entry. A graph or a list will be generated from previously entered journals with the ratings as data points. 

Using this simple DSL, users will be able to track their moods/well-being with ease and log a simple journal entry with speed, in addition to being able to retrieving their previous entries in a list mode or a graph mode. If they choose to see the trend of their moods in a graph, they will have the option of saving the graph as an image on their computer by clicking on the save icon on the bottom left of the graph.

To us MoodTracker, the user will have to open Terminal or other command line interpreter available on their computer. 
(Please read README.md to get more detailed instructions.)
It is assumed that Python 2 is already installed on the user' computer.

Once they successfully run the python script, main.py, they will be prompted with a text menu with options of things they can do using this DSL.

The text menu should look as the following.

> 1. Write a journal entry

> 2. Graph to see the trend of your moods from previous entries

> 3. List to see your previous entries

> 4. Exit

If they choose option 1, they will be prompted with the following message that has been written to guide the users through the rules and syntax of the DSL.

> Follow the rules laid out below to write your journal.
  
> On {date}, I felt {what}, because {reason}, rated {number for rating}, color {character},
  
> And the characters you can enter to choose a color for a bar in the graph are the following:
 
> b = blue, g = green, r = red, c = cyan, m = magenta, y = yellow, k = black, nc = default

As seen in the above, the syntax of this DSL looks a lot like natural languages, which contributes to the convenience for the users. Thanks to the natural-languages-like syntax of the DSL, users without programming background don't have to learn a general-purpose language to store a set of journal entries, retrieve the stored data to generate a graph or a list. 

An example entry would be:

> **On** Dec 1, **I felt** happy, **because** I drank hot cocoa, **rated** 9, **color** r,

Each journal entry is consisted of the components of when, what, why, rating, and color. 

* In the place of date, users can enter it in one of the formats below. For example, to say Dec 12th 2014, they can write:

  12 04 14, 12-04-14, 12/04/14, 12 04 2014, 12-04-2014, 12/04/2014, 2014 12 04, 2014-12-04, 2014/12/04, December 12 2014, Dec 12 2014, 14 12 04, 14-12-04, 14/12/04, Dec 12 14, December 12 14

  Users also have a choice of not specifying the year. Then, the year for the entry will automatically be set to the current year.

  In addition, date can be entered as one of the following and it will be automatically converted into a Python datetime object that corresponds to the date:

  today, yesterday, previous day, a day ago

  Lastly, users also have the option of, in the place of date, saying n days ago, where n is an integer between 1 and 30.

  This computation of dates is done in the file "parseDate.py". Below shows the examples of the date conversions. 

  `parseDate.convertDate("nov 11")`

  > datetime.date(2016, 11, 11)

  `parseDate.convertDate("nov 11 2016")`

  > datetime.date(2016, 11, 11)

  `parseDate.convertDate("november 11 2016")`

  > datetime.date(2016, 11, 11)

  `parseDate.convertDate("11 11 2016")`
 
  > datetime.date(2016, 11, 11)

  `parseDate.convertDate("11 11")`

  > datetime.date(2016, 11, 11)

  `parseDate.convertDate("11 11 16")`

  > datetime.date(2016, 11, 11)

  `parseDate.convertDate("11/11")`

  > datetime.date(2016, 11, 11)

  `parseDate.convertDate("11-11")`

  > datetime.date(2016, 11, 11)

  `parseDate.convertDate("3 days ago")`

  > datetime.date(2016, 12, 6)

  `parseDate.convertDate("today")`

  > datetime.date(2016, 12, 9)

  `parseDate.convertDate("yesterday")`

  > datetime.date(2016, 12, 8)

  `parseDate.convertDate("previous day")`

  > datetime.date(2016, 12, 8)
  


A sample graph would look like the image below when the inputs for 6 entries look like this:

`On Nov 11, I felt nothing, because nothingnothing, rating 4.5, color g,`

`On December 12, i felt good, because i went shopping, rating 7.5, color b,`

`On 12/02, i felt happy, because i drank hot cocoa, rating 8, color nc,`

`On Dec 6 2016, I felt this, because something happened, rating 4, color r,`

`on 16 12 7, I felt okay, because nothing happened, rating 5, color m,`

`on today, i felt good, because i didn't have any classes, rating 8, color c,`


![](https://github.com/wpark/MoodTracker/blob/master/sample.png)

With the same set of inputs, the list mode will show the following:

![](https://github.com/wpark/MoodTracker/blob/master/sampleList.png)


* As seen in the instructions that pop up when the user chooses option 1 from the menu, users are to enter character(s) in each entry to specify a color of the bar that corresponds to that particular entry in the graph. 

  The available colors are listed in the following:

  b = blue, g = green, r = red, c = cyan, m = magenta, y = yellow, k = black, nc = default

  When they enter "nc" in the place of color, they are setting the bar color to the default color, which is Magic mint (#AAF0D1).


* Each journal entry is added to an OrderedDict from Python's collections. So the users do not have to worry about entering the journals in the chronological order. The dictionary will be automatically sorted in the chronological order, once the user has written an entry. The keys of this sorted dictionary are the Python's datetime object, while the values are the lists of entry components as strings, [what, why, rating, color]. 
Following is an example of what the sorted dictionary looks like when it's of the same 6 input entries from above.

  > OrderedDict([(datetime.date(2016, 11, 11), ['nothing', 'nothingnothing', '4.5', 'g']), (datetime.date(2016, 12, 1), ['good', 'i went shopping', '7.5', 'c']), (datetime.date(2016, 12, 2), ['happy', 'i drank hot cocoa', '8', 'nc']), (datetime.date(2016, 12, 6), ['this', 'something happened', '4', 'r']), (datetime.date(2016, 12, 7), ['okay', 'nothing happened', '5', 'm']), (datetime.date(2016, 12, 8), ['good', "i didn't have any classes", '8', 'y'])])

  This sorted dictionary is stored in and loaded from a text file using pickle. 

  For now, due to the time constraint, I have not implemented this DSL in such a way that users would be able to make changes in the entries they already wrote. So once an entry is added to the dictionary, it can't be changed. 
However, to make sure that that users write the entry in the right syntax and rules, there exist helpful error messages.

* When the user chooses the option 1 to create an entry, the function called "errorHandling()" is called and it takes in a list of strings ([what, why, rating, color]), a datetime object (when), and a string (characters for color). 

  When the string inputted for when is passed onto the function "convertDate()" from parseDate.py and it's not in the format that is recognized, it returns None. So the function errorHandling() checks if the input datetime object is None, and if it is, it prints `Error: Please check if the date is in a right format.`. Then, the user will be prompted with the text menu again. No entry has been added to the dictionary. 

  Then, errorHandling() checks if the input string received in the place of rating is a number. It can be any number, including decimals, between 0 and 10. If the string isn't a number, it prints `Error: Please check if the rating is a number.` and the user will be prompted with the text menu. No entry has been added to the dictionary. 

  Lastly, errorHandling() also checks if the input character(s) received in the place of color is, in fact, one of the characters available ('b','g','r','c','m','y','k','nc'). If it isn't, the user will be prompted with the text menu, with this error message, and no entry has been added to the dictionary: 

  > Error: Please make sure the character(s) you entered for color is one of the below. 
  > b, g, r, c, m, y, k, w, nc

  If there are no errors detected, errorHandling() calls another function called "add_entry()" that adds the input entry to the ordered dictionary, sort the updated dictionary in the chronological order, and then store the sorted dictionary(OrderedDict) using pickle in a textfile called journal.txt. 

* As explained above, the input to the program in MoodTracker is a long string, that should look a lot like a sentence in the natural language. This string has to be in a certain syntax, which is in the form of `On ____, I felt ____, because _____, rated _____, color _____,`. The letters can be upper or lower cased.This single string is taken in as an input. 
  
  Output can be in two different forms, depending on which option the users choose from the menu. If they choose 2, the graph mode, they are provided with a graph that shows the trend of the users' moods, therefore, helping them track their well-being easily. The other option of output is the listmode, where users can see their previous entries. Each entry in the list shows the components of what, why, and the rating. And each entry is numbered, so that users can see very easily how many journal entires they have written. Please see the images provided above for a sample graph and a sample list. 

* I found a Python command line tool (https://github.com/askedrelic/journal) that's similar to my DSL in that it lets users enter journals. However, the way users use this tool is vastly different from the way users would use my DSL; With this tool, the user doesn't have to follow any syntax rules, but just type in a string. And that entry will be saved in a text file. This may get very messy, since each entry is stored in a text file separately from other entries. To view what they had entered, they can say "journal --view" followed by a string that represents when, such as yesterday, 12 days ago, 8/14. Then, they will be presented with the string that inputted as an entry on that particular day. There are no other forms of seeing the entries (e.g. graph), so this tool can't really be used to **track** users moods. It's simply logging a journal. Also, it seems like with this tool, it's not possible for the user to see all the previous entries in a list or at once. They have to specify which entry from when they would like to see, which seems very inconvenient. 

* I solely used Python to implement MoodTracker, mainly because of the various graph Python libraries that are available free at charge. The graph plotting library I ended up using is called matplotlib (http://matplotlib.org/index.html). Another benefit of using Python was that it is easy to create an image and let the user see it without having to open another application, since Python is built in such a way that it easily interacts with GUI.

  At the beginning of the project, I considered using Scala for the parsing part of the DSL, because Scala offers great parser combinators. However, I was not entirely sure how to bridge the Scala part of the DSL and the Python part. I found a Python parsing package (https://github.com/r1chardj0n3s/parse) after hours and researching. This package is included as "parse.py" in the MoodTracker folder.

* MoodTracker has been designed specifically as an external DSL, so that users even without any programming background can use it, without having to learn any general-purpose languages, including the host language, Python.  

* As an external DSL, MoodTracker, I believe, is very far away, in terms of looks, from any general purpose language, including Python. It looks almost like the natural-language, except that you wouldn't say "On today", or "On yesterday" in English, and that you don't have to put a comma after every component of a sentence.  

  Also, in terms of what it can do, I would say MoodTracker is very DSL-y. Even though users have enough expressibility, their flexibility doesn't extend beyond a point of the initial purpose of the language, which is to create a graph and a list from simple journal entries. They can't plot any other graph than a bar graph that plots the ratings they inputted in their entries or build something else using this DSL as if it was a general purpose language. The purpose of this DSL is very "domain-specific", which is simple tracking and logging of users' moods in the form of journals. 

* MoodTracker is composed of 3 Python files: main.py, parseDate.py, and view.py

  1. main.py is the the file that asks for and takes an input from the user. It imports the two other files, parseDate and view, as well as using pickle and the parsing package(https://github.com/r1chardj0n3s/parse).
     
     It has a function called "is_number(s)" which takes in a string s. It takes the input string that the user has entered in the place of rating, and return True if it's a float. 
  
     main.py also has a function called "startEntry()", which takes in no input. It first asks the user for a raw_input in the form of a string.Then, using the parsing package, it parses the string input to fetch different parts of the string as components of an entry: when, what, why, rating, and color. The components of what, why, rating, and color are put into a list, while when_date is passed into a function called "convertDate(string)" from parseDate.py. In the return statement of startEntry(), the function errorHandling(list, datetime, string) is called. The explanation of this function has been provided above. 

     This is a part of the code for the function startEntry() to show how parsing is done:
     
     `when = parse("On {when}, I felt {what}, because {why}, rated {rating}, color {color},", entry).named['when']`
     `what = parse("On {when}, I felt {what}, because {why}, rated {rating}, color {color},", entry).named['what']`
      
      And below is an additional example to show how parsing would work with a certain input:
      
      `import parse`      
      
      `entry = 'on yesterday, i felt good, because i slept a lot, rated 8, color y,'`
      
      `print when = parse.parse("on {when}, i felt {what}, because {why}, rated {rating}, color {color},", entry).named['when']`
      
      ` > yesterday`
      
      When the input has the right format of the date, a number as the rating, and right character(s) for color, errorHandling(list, datetime, string) calls a function called add_entry(list, datetime). Then, add_entry loads the dictionary of previously written entries using pickle, update the dictionary with a new key (datetime) and a new value ([what, why, rating, color), sort the dictionary in the chronological order, and store the sorted OrderedDict back in the textfile using pickle. 

     The sample process of loading and sorting the dictionary is done in the functions createGraph() and createList(). Thye load the dictionary of entries, sort them in the chronological order, and each call a function from view.py, drawGraph(dictionary) and listmode(dictionary).

     Lastly, main.py contains a few lines of code that print and operate the text menu for the users and call functions corresponding to what the users choose. 

     So main.py can be considered to act mainly in the back-end but have a little operating in the front-end as well. 

  2. parseDate.py
     parseDate.py's main purpose is to convert a input string into a Python datetime object. It is consisted of 3 functions: convertDate(string), n_days(string), and date(string). convertDate(string) check if the input string says "today", "yesterday", "previous day", or "a day ago", and converts it into a datetime object correspondingly. If the string is not one of those, it then checks if it is "n days ago", where n is an integer between 1 and 30. If it is, the function n_days(string) is called. If not, it goes to the else statemet, which calls the function date(string).

     date(string) sees if the string matches any of the conventional date formats. (See the beginning of this document for more information). If the input string does not match any of these, the function returns None. 

     A lot of the code in parseDate.py has been taken from the feedbacks/open-source-code I found on the internet (e.g. stackoverflow, github). Based on the functions in it, parseDate.py can be considered to be completely in back-end of the DSL.

  3. view.py is entirely front-end, since its two functions, drawGraph(dictionary) and listmode(dictionary), generate the graph and the list that are shown to the users when they choose the options to see them from the menu. 

     drawGraph(dictionary) uses the API of matplotlib.pyplot to plot a bar graph. It takes in a sorted dictionary of entries, and puts all the ratings into a tuple for the y-axis. For the x-axis, the function takes all the dates from the keys of the dictionary and put them into a duple. So the graph has 0 to 10 on the y-axis to record ratings and the x-axis the dates in the form of month(number)-day-year.

     listmode(dictionary) simply iterates through the sorted dictionary and prints out one entry at a time. 

* I am pleased with the fact that MoodTracker lives up to its name; It is very easy to see the fluctuations of the user's mood in a bar graph, and it's also very easy for the user to make a record of their moods, since they sipmly have to rate their feelings with a number between 0 and 10. I am also happy with the expressibility that's given to the user, mainly their ability to choose a color for a bar that corresponds to each entry just by entering a character. The graph can be easily saved in a png file, which adds to what the user can do with this DSL. 

* I wish I had the time to achieve the stretch goals I laid out for myself at the beginning of the project. I wanted to have an additional component of where that is in the form of `at {where},` in the entry and have it optional. However, due to the limitations of the parsing package I used, I found it too hard to make a component optional while keeping the rest compulsory. 

  I would have also liked if the user could say `Thursday` and the string would be automatically converted into a datetime object that corresponds to the most recent Thursday. 

  Additionally, I would have liked it if the user had the flexibility of being grammatically wrong slightly. For example, it would have been nice if the string would be converted into a datetime object correctly even if the user missed a space between 3 and days in `On 3 days ago` 

  Lastly, I wish I followed through my initial plan of allowing users to choose a type of graph they want to create from previously written entries, like bar, scatter, pie, etc. For now, MoodTracker only offers bar graph. 

* My initial evaluation plan included feedback from my critique partners and getting one or two people to test-use my DSL, and I have successfully made use of both. My critique partners gave me a feedback that because each journal entry is about the user's overall mood of the day, they shouldn't have to specify where. So based on their feedback, I got rid of the "where" component of the entry, so this was a major syntax change in my DSL. 

  I also got two people, one of who does not have any programming background, to test-use my DSL briefly to make sure that my DSL was being implemented in the right direction and in line with the purposes of the DSL that I laid out initially, and to see if it's really easy for the users to track and see the trends of their well-being using my DSL.

* The troubles I ran into are deeply related to the stretch goals I failed to achieve, stated above. I wanted to have an additional component of where and have it optional, since not every journal entry needs a particular place where something happened. However, it seemed impossible to make something optional using the parser package I used. This would have been possible if I used Scala or Haskell for the parsing part and kept using Python for plotting a graph, since Scala and Haskell provides such great parser combinators. 

  I also wanted to let the user write a day in the place of when. For example, they would have said "Thursday" and the string would be automatically converted into a datetime object that corresponds to the most recent past Thursday. I imagine this wouldn't have been too hard; Find what today's day is, how many days it is apart from the when component of the input string, and decrement from the current date by that many days. However, I had the time constraint, which led me to push this to last minute.
