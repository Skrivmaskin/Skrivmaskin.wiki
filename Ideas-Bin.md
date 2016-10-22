# Intro

Please add ideas with some context (if needed) below. Once an idea becomes something we definitely want to do, we can promote it into the Issues page and track it.

Try to attribute (with braces and brackets), whether the idea is something about the Sample App or Core, and who came up with it.

If this gets huge I'll pull it out into a sidebar.

# Ideas

### [Sample App] Preview in Designer Mode (Oliver)

This might be best done as an optional third column, rather than a pop over or a tooltip or something else - the idea is that for every line of text (including compound elements like a sequential or a choice), the preview would say something about a compilation error (if there is one) or run the generator (with a fixed random seed or maybe not) and generate the output.

Then the user could collapse everything at a certain level and check that the text scans ok.

### [Core] Support for a full scripting language instead of JSON (Oliver)

Branched out into a new page - see Scripting.

### [Core] Support for multiple choice variables (Oliver)

More in scripting on this idea. Plays well with the below.

### [Core] Support for IF..THEN..ELSIF..ELSE and typed variables (Oliver)

This needs thought! Some thoughts in Scripting as well, as I think it could be a decent reason to convert to a different format from JSON.

### [Core] Inactive Design nodes (Oliver)

Instead of/as well as doing comments, we could just make nodes go dark.

### [Sample App] Start from existing copy and reverse engineer the template/project from that (Jonas)

The idea goes roughly like this:
* Paste in some existing text.
* Hit some button/menu item to split by "." or something to convert into a sequential.
* Highlight some word and hit "Convert to variable" and then it'll help you make that into a variable definition.
* Highlight an existing sentence (text node) or a phrase within a sentence and hit "Convert to choice" and it'll ask you for synonyms.

So you can ultimately start from one rough outline of how you want it to look and end up with the template for hundreds.

This could be a decent v1 feature for Script mode.

### [Sample App] Locate source in Project from word in generated text (Asa)

Given a generated text, find where in the underlying project any given word came from. This will help with e.g. misstake corrections etc.

### [Design View] Progress tracking (Asa)

The spec always comes with very strict requirements on text length, number of paragraphs, minimum frequency of certain key words etc. It would be good to have progress indicators in design view stating things like word count (probably something like mean/max/min), usage of keywords, number of paragraphs etc. 

### [Core] Support for "synonym variable" (Asa)

A global version of {synonym 1| synonym 2 | ...} that functions like a variable. E.g. I define RAT = {rat | pest | vermin }. The machine replaces RAT by any of the three at random.

### [Core] Support for macros (Oliver)

A macro is an identifier for a piece of code that will be substituted in and executed every time. So, for example, you could have a synonym variable (the choice is made once and replaces the variable throughout) and a synonym macro (every time the macro is seen, a new choice is made).

### [Core] Language quality control (Asa)

A common critique from the editor is that language quality is poor due to e.g. repetition of certain words and sentences starting in the same way. Simple statistic on occurrences of most common words and sentence would help catch this.

[Edit: (Oliver) I changed to Core since I think this is something that could be provided as a nice common service, and simply used by the Design View to provide a Status Bar or report.]


### [Core] Dynamic attribution controlled filtering (Asa)

Ability to mark node with attributes which have the effect of marking the node as inActive if not set. 

E.g. 

Purpose:
   - Price
   - Features 

Target audience:
   - Family
   - Young 
   - Neutral


Choice:

     - We have many different add on features. [Feature]

     - Our price is very low. [Price]

Choice:

     - You can choose features like gps and kid seat. [Feature]

     - We are cheeper than all competition. [Price]


If Purpose is set to [Price] than the sequence would look like:

Choice:

     - Our price is very low. [Price]

Choice:

     - We are cheaper than all competition. [Price]
 
etc. 


### [Core] Dependent variable with library function (Jonas)

Have variables that 

a) Have a value that is a function of the value of another variable.

b) Way to save many value for many different values of master variable. 

Say that the master variable it [CITY] and the slave variable is [PARK]. Then the value of [PARK] is a function of [CITY] and the template should contain multiple possibilities. Somewhere there would be a list like:

New York -> Central Park
London -> Hyde Park
Stockholm -> Hummlegarden

etc. 

