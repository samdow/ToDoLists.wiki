# Design notebook entry

## Last week's critique

Michael's feedback on the grammar was very thorough and helpful. There were some things
I had thought of, specifically the day names, but had not prioritized because I was focused
on the more technical features, like adding prioritization and other features. It was
very helpful and reminding me of what is the most important to the users.

## Description

This week, I made the parser work, figured out how to make a program run, and added to
the IR to set up for prioritization and changing the start day of the week. Right now,
a user can change the start day of the week, but they must do it in the source file, so 
it's not how I want the user to change the start day in the end.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**  
Right now, the most pressing issue is adding to the parser to make a grammar that
is easier to use and can use some of the new feature (prioritization).

**What questions do you have for your critique partners? How can they best help
you?**  
What is the most effective way to denote priority? I've heard a numeric scale is the 
best, but am uncertain about how to implement it. I am worried that having  
`taskName due/by day priority 1`  
is somewhat clunky and also may be confusing if priority 1 is the highest or lowest 
priority. Another idea I've heard is using exclamation points to denote priority 
(no exclamation point is least priority and more exclamation points is higher priority).
I know that there will be documentation on how to use the language, but I hope that it's
intuitive enough that someone could look at some example programs and figure out
the big concepts.

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**  
I spent 9 hours this week.
