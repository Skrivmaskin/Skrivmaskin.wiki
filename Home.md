# Intro

Hello team.

Welcome to the Skrivmaskin Wiki.

We can use the Ideas Bin page to put our future visions in and ignite a discussion (not sure how to do that here yet).

Please write in English where possible!

Use the Issues page (outside of the wiki) for reporting bugs and progress on fixes and concrete features, this is more for having a place where crazy future features can live on.

## Terminology

A quick word on terminology as it will help us communicate ideas.

What we have is basically a four phase process. Script/JSON -> Design -> Compiled -> Generation.

The Script input (currently JSON) is parsed into a Design "tree" or "project". The lines of text that form sentences are kept intact at this stage, and there is a tree like structure containing "Sequential", "Choice", and "Text" nodes (among others). This is then "compiled" into a Compiled tree/project. Those lines of text from before are broken up and we have a more complete tree, include "Sequential", "Choice", "Variable", and "Text" nodes.

The whole thing is "declarative", meaning that all "Variable" items need to be stated up front. This is where you have a special word like CITY and the user gets the chance to fill in the blanks, based on a description (e.g. "Please fill in the city.") and a suggestion (e.g. "London").