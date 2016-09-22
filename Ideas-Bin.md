# Intro

Please add ideas with some context (if needed) below. Once an idea becomes something we definitely want to do, we can promote it into the Issues page and track it.

Try to attribute (with braces and brackets), whether the idea is something about the Sample App or Core, and who came up with it.

If this gets huge I'll pull it out into a sidebar.

# Ideas

### [Sample App] Preview in Designer Mode (Oliver)

This might be best done as an optional third column, rather than a pop over or a tooltip or something else - the idea is that for every line of text (including compound elements like a sequential or a choice), the preview would say something about a compilation error (if there is one) or run the generator (with a fixed random seed or maybe not) and generate the output.

Then the user could collapse everything at a certain level and check that the text scans ok.

### [Core] Support for a full scripting language instead of JSON (Oliver)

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

### [Core] Support for IF..THEN..ELSIF..ELSE and typed variables (Oliver)

This needs thought!