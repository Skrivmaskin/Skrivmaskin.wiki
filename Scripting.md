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

You could go quite far with this, for example, users could use includes to separate out their files into projects like in the original samples. My proposal there would be that those nodes would show up as read only in the design view (in the sample app), and Design -> Script conversion would detect changes and have to rewrite the data inline. You'll notice the design view deliberately supports IEquatable already for caching at compilation, but conversion back to Script format could utilise it also.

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

### Frameworks and Samples to consider

1. Roll your own. This will be fairly efficient, given the fairly tight example syntax above, you can make a lot of assumptions about lines and first characters. You may need an escape on the first character (for text input) but it actually might be the best way to do this. Don't forget comments though. This is quite possible the best option though. Empty lines should be kept around as "invisible comments" or something.
2. Irony. I've measured the performance of Irony a bit and to be honest it might be a little lacking. 11ms to parse a fairly simple input. So in the case of compilation from design to compiled trees, that will require a caching layer over the top, which is fine - I was going to do that anyway, but for a multi line thing, it will need some experimentation to ensure that it's not prohibitively slow. We cannot block the UI thread for too long if we are going to provide a "Script" pane/view for example, so would either need to send compilation out to worker threads to deal or maybe something smarter.
3. SourceEditor. This is a Xamarin sample I think. It may help with syntax highlighting but I am not sure it will give us the parser per se.
4. A combination of all three?