# Scripting Support

JSON is a good starting point for storing the design tree, but may not be best for users to edit outside of the designer. I suspect we'll want to move quickly to support an entire multi line scripting format. Feature ideas below.

### Basic gist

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
