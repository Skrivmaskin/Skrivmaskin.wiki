# Scripting Support

JSON is a good starting point for storing the design tree, but may not be best for users to edit outside of the designer. I suspect we'll want to move quickly to support an entire multi line scripting format. Feature ideas below.

## Basic gist

For example, instead of using JSON, the input format for the design project could be a script that compiles into a design tree.

We get to choose this format and it's pretty easy to do - it's just a bracket counter - but as an example format:

    @begin
    @vars
    define BRAND "Which brand do you want to generate for?" "The Samson Brothers"
    define BRAND variant Possessive "The Samson Brothers'" -- Use this to deal with grammatical variants
    @endvars
    @seq
    Some free text here.
    @choice
    This might insert this for the [BRAND].
    Or maybe the [BRAND] might get this sentence.
    @endchoice
    @br -- paragraph break
    Some final remarks.
    @endseq
    @end

## Feature Ideas

### Resource includes

Could support syntax for including header files so that users can build up repositories of reusable components that they can then thread together.

You could go quite far with this. For example, users could use includes to separate out their files into projects like in the original samples. My proposal there would be that those nodes would show up as read only in the design view (in the sample app), and Design -> Script conversion would detect changes and have to rewrite the data inline. You'll notice the design view deliberately supports IEquatable already for caching at compilation, but conversion back to Script format could utilise it also.

### Multiple choice

Could support declaring that a variable only has a few options. For example:

    define GENDER ("Male"|"Female"|"Attack Helicopter")

Run view could then offer a drop down list so that the user can easily set that up.

### Dependent variables

Not sure we have the need to type variables but it seems like IF..THEN..ELSIF..ELSE..END could be implemented in terms of strings within variable declaration blocks. For example:

    @vars
    define GENDER ("Male"|"Female"|"Attack Helicopter")
    define GENDERPRONOUN IF GENDER = "Male" THEN "He" ELSIF GENDER = "Female" THEN "She" ELSE "Ze" END
    @endvars

## Frameworks and Samples to consider

1. Roll your own. This will be fairly efficient, given the fairly tight example syntax above, you can make a lot of assumptions about lines and first characters. You may need an escape on the first character (for text input) but it actually might be the best way to do this. Don't forget comments though. This is quite possible the best option though. Empty lines should be kept around as "invisible comments" or something.
2. Irony. I've remeasured performance of this, and actually <100ms for our test project may be ok. A caching layer might still be worth it, or using threads to do some of the work.
3. SourceEditor. This is a Xamarin sample I think. It may help with syntax highlighting but I am not sure it will give us the parser per se.
4. A combination of all three?

## Notes and considerations

1. Design tree supports inactive nodes, which is inherited (i.e. a choice can be inactive but all its sub nodes be active, however the parent wins this and during compilation, the entire choice gets excluded). How does that look in terms of the scripting language?
2. Do we just exclude blank lines, but maintain a line number in the design node, in order to allow the user to have random blank lines in their script but not have to worry about them in design mode?
3. Are comments just inactive text nodes?

## Plan

Getting this right is quite key so we want to involve everybody at an early stage. I was thinking if Jonas maybe could write a demo script file then we can go from there.