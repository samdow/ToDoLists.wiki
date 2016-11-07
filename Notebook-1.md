# Design notebook entry

## Last week's critique
Michael's critique from last week was very helpful in looking at a lot of the design 
decisions that I thought I had considered and had not yet. He mentioned including a 
mechanism to check off tasks in the structure of a "print-read-eval loop" from class. 
I think this will be very useful to the project because having an updated to-do list is
important for prioritizing and, honestly, checking items off of a to-do list is the most 
satisfying part of even keeping a to-do list. So, I think this will be a very useful feature
to have, although we'll see if it's better to have it as just a function or as a constant
loop. He also mentioned the idea of task dependancies, which may be a feature to add later.
As of right now, I was going to implement it as each task is distinct without dependencies.
Although, it may be interesting to see what's important later.

Another point Michael brought up that will be important in a couple weeks as
we do evaluation will be the idea of how to evaluate user feedback because people may
say that a version is fine if it works even if there is a better syntactic choice.
I hope to continue to think about this in the next couple of weeks because I agree
that leaving the design choice to a tester seems like it is putting undue pressure
on them and asking them to do the work that I should be doing.

For this week, I have not modified much of my code based on the feedback because
my focus was on the IR. However, next week's design will be very influenced by
Michael's feedback as I get more into parsing and language design.

## Description

The big milestone for this week was finishing the initial intermediate
representation for my language. Right now, it can only take in categories with tasks 
and return a way of organizing those tasks so that they are sorted by their
dates. This is very basic right now and one big change from my original design
is that as of right now it cannot allow for different timelines. Everyone must use
a Sunday, Monday, Tuesday, ... , Saturday timeline. I'm hoping to change this in
a future version because this week was about simply making an IR that worked
and a pretty printer so that when I can focus on making the parser this week
and when the parser works there is a readable input and output.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**  
The most pressing issue for my project this week is making a parser, which also
means making syntax design decisions this week. I hope to evaluate the syntax
after this week by writing a short manual and showing it off to friends to see
if they can figure it out without my help or if there's wording in either the
manual or a different syntax that's more helpful.

**What questions do you have for your critique partners? How can they best help
you?**  
This is a very preliminary IR, supporting only the most basic functionality. 
Along with commenting on if there's any way to better the IR already there, I
would appreciate comments on what the next feature should be. I was thinking
that the next feature to work on that would be the most useful would be prioritization
so that if there's two tasks that have the same due date there would be a 
conflict resolution to this. Although, another feature to work on may be allowing
the user to set their own timeline instead of the Monday, Tuesday, Wednesday, etc.
one hardcoded into the language. Which of these seemed the most important
or is there a different feature that seems like it should be the first feature
that I should add?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**  
I spent 9 hours this week.