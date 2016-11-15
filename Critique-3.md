Critique by: Michael Sheely
I like the look of your grammar it seems nice and simple which should help users understand it quickly.  I'll note below the things that I noted while you had us doing the activity where we created a mock schedule so that you have them for reference:
 * I initially forgot to indent my entries even though I was told at the beginning that the parser would be whitespace sensitive.
 * I was curious if there would be a way to leave comments in the source for the todo list
 * I wanted to write the full name of the weekday, so it might be nice if both "sunday" and "Sun" were accepted.
 * There might be two things due on Tuesday, but one at 8:00am and one at 11:59pm.  There is a huge difference between these two. There were three reconciliations I could think of:
  * Leave the grammar as is; the todo list is there to remind the user what is due the next day, it's up to them to recall the times for the various assignments.
  * Leave the grammar as is; if the use would like to have the 8:00am assignment show up before the 11:59pm one, it's up to them to assign an appropriate priority to the early assignment that takes into account both how much the user cares about it and how much earlier it is due than the other things on that day.
  * Modify the parser; the user may now add a time after the day of the week to represent when in that day it is due.  This could lead to conflicts over how to present the information to the user, order by time of day or by user defined priority?
 * Somewhat inspired by the previous conflict between information presentation, I was thinking of introducing another dimension, one of color.  In this way, order could represent the actual temporal ordering of due dates, while intensity could represent user defined priority.
 * I also found myself wanting to use the word "by" rather than the word "due" to say when a task needed to be completed if that task was not an assignment.
 * I might try to break the parser by adding the word "due" or "by" to the name of the task.
 * I would be a little sad if tabs were necessary.  It's not super fun to do that in a Makefile and many of the cs5 errors I help people with are due to the fact that tabs look the same as a collection of spaces.

I also took a look into your repo.  Great job already having tests written!! I have not even started writing any of my tests, and I really should get on that for my parser as well!

I took a look at the `build.sbt`, but I don't really know much about all of scala's internal structure.  I was wondering if some of the dependencies such as the `"org.scalafx" % "scalafx_2.11" % "8.0.5-R5",` or the `"org.scalactic" %% "scalactic" % "3.0.0"` ones are extraneous or if having extra dependencies could prevent compilation, or if there's anything that still depends on a picobot library that doesn't exist in this new directory.  Good luck with the compilation! Maybe Prof Ben will know!

I really like the syntax in general, with the one exception that I wish I didn't have to indent my tasks with tabs.  I really do like your idea that categories should be separated by a newline to demarcate where one category ends and another begins!  

It looks like you accidentally committed several of your `.DS_Store` files within `src/main/scala/todolist`.  (oops, my 70 grutor is showing!)
