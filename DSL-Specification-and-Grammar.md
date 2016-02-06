TODO
  - Fill out more sections
  - Put in some ideas for testing
  - put in examples

# Resources

  - A great quick getting started resource this this article by Saša Jurić
    - http://theerlangelist.com/article/macros_1

# Purpose
The purpose of the textual BlockyTalky DSL layer is to have a (near) 1-to-1 correspondence with the block language. By making the block language <-> the DSL, we hope users can sketch programs in the block language and discover the API visually, see what code that turns into textually, and then modify, add new elixir code, etc.

The BT DSL makes extensive use of the macro system to turn a declaration of events and callbacks into an elixir module of a form that the Blockytalky [[UserState and Runtime System]] can recognize and consume.

In traditional CS terms, think of the Blockytalky.DSL module as a mini-compiler (syntax, intermediate representation, and code gen) that produces elixir programs for Blockytalky.UserState to use.

For now, a particular BT DSL program is given the module Blockytalky.UserCode and is called by this identifier by UserState. 

# Examples
A BT DSL Program has the following form:
<pre><code>
defmodule Blockytalky.UserCode do
  use Blockytalky.DSL
  
  [EVENT] [OPTIONS] do
    [COMMAND]
    [COMMAND]
    ...
  end
  ...
end
</code></pre>

- `defmodule` identifies this program as the UserCode that UserState expects and contains the blockytalky program within its `do ... end` block
- `use Blockytalky.DSL` lets the elixir compiler know it is a BT DSL program and not a generic elixir module.  
  - [relevant code](https://github.com/LaboratoryForPlayfulComputation/blockytalky/blob/master/blockytalky/lib/blockytalky/lang/dsl.ex#L23-L44)
  - The code injected into the module adds a default implementation of `init` and `loop` functions that UserState calls. Think of this like the typical arduino style loop where init gets called once and then loop gets called every clock tick. Clock tick speed is set in the config in milliseconds.
- an __event__ is any macro like "when_*, while_*, start, repeatedly, and def*" where the * is replaced with some domain specific event identifier. Students can think of these simply as BT standard library function calls that are accompanied by a `do ... end` body.
  - [relevant code (start and repeatedly)](https://github.com/LaboratoryForPlayfulComputation/blockytalky/blob/master/blockytalky/lib/blockytalky/lang/dsl.ex#L49-L58)
  - What all of these macros do is construct a no arg lambda `fn -> ... end`, where the `...` is the same `...` in the `do ... end` body and sends it to UserState for scheduling.
  - There are 2 types of schedule categories. :init and :loop. lambdas pushed onto the init stack are called when UserState (runtime system) starts the program and calls UserCode.init(:ok). lambdas pushed onto the loop stack are called every clock tick after UserState polls relevant IO apis like hardware and music by calling UserCode.loop().
- an __option__ is an arg or arglist to the __event__, exactly like an argument to any function call.
  - e.g. `when_receive "hello" do send("someone said hi to me") end`
    - "hello" is the argument (message) that when_receive expects.
    - when_receive uses this to push a lambda onto the loop stack that looks like `fn -> if dequeue_message == "hello" do ... end`
- a __command__ is any valid Blockytalky DSL function, macro, or elixir function that belongs in that context.
  - most __commands__ are valid in any context, but some change depending on "where" they are called from. Send message, for example, has a different code gen when it is being called from a musical context since the message is being sent from a sonic pi program and not the elixir program.

## Time and Events

## Hardware
## Messaging
## Music
The music macros use Elixir pattern matching to Transform a simplified, declaritive syntax for making melodies into Sonic Pi programs as followes:
<pre><code>
start do
  cue :melody
end
defmotif :melody do
  play :C4 4
  play :D4 4
  play :E4 4
end
</code></pre>

into:
<pre><code>
start do
  motif(:melody) |> cue
end
def motif(:melody) do
  my_melody = []
  my_melody = my_melody ++ SonicPi.play(:E4, 4) # returns a string snippet of a sonic pi program
  ...
  my_melody
end
def motif(a), do: error "no motif named #{a}"
def cue(list_of_sonic_pi_program_snippets) do
  list_of_sonic_pi_program_snippets |> clean_up |> concat |> send_to_sonic_pi
end
</code></pre>

Without expanding start do to show how it turns the call to cue into a lambda and passes it to the runtime system, you can see how the music macros build musical DSL programs to send to a third party service in such a way that 
  - doesn't crash the student's program if stuff goes wrong
  - hides the nasty details of writing sonic pi code in elixir

It is trivial to replace the guts of the macros defmotif, cue, etc. (quote do ... end) with other function calls without:
- getting rid of the library code they call for reuse
- having to change the blocks or textual dsl patterns the students use.

For any less-drastic modication, such as manipulating the duration or pitch values via transformation, you just need to keep in mind the context you're macro will appear in. For example, if your DSL code looks like this:
<pre><code>
defmotif :melody do
  shift_pitch :up, 3, :half_step do
    play :E4, 4
  end
end
</code></pre> 

Notice that your new macro `shift_pitch` is going to occur inside of the defmotif macro and will be invoked when defmotif `unquote(body)`'s. 

In this particular example, the body is unquoted inside of a generated function definition, so it might be good to introduce a var! that the `play` macros can read from to know what to do.

You could also instead decorate the entire motif using an `@attribute`. But also think about edge cases, specifically if you recursively have multiple macros of the same as valid such as:
<pre><code>
defmotif :melody do
  shift_pitch :up, 3, :half_step do
    play :C4, 1
    shift_pitch :up, 3, :half_step do
      play :C4, 1
    end
  end
end
</code></pre>
Especially when introducing new vars!

# Adding a macro / function
## How macros work (in blockytalky)
It is highly recommended to read _Metaprogramming Elixir_ by Chris McCord, but please consider the following 5000ft view.
## Correspondence to Blocks
Each top level block (that is rounded block) should correspond to a top level macro. These top level blocks tend to have a body in which you can click together a sub-routine, so do macros want to capture a body inside of a `do ... end`. 
## Format
If you are familiar with the art and craft of _Compilers_ then you may view programming languages typically as an assembly line that looks like: `Lexing -> Parsing -> AST -> Intermediate Representation (AST) -> Target (ASM)`. Metaprogramming in elixir is not much different, except we get to benefit from the following rules:

- All DSLs in Elixir must also be valid elixir (syntactically), so the elixir parser/lexer can give us an AST for free
- Our target in this case is also Elixir, it is just special Elixir that is knowledgeable of our runtime system that we don't want kids writing code in at first glance (like giving a kid OpenGL to start with, yeesh!)
- Elixir provides the constructs defmacro to pattern match on incoming ASTs and quote/unquote to generate new ones from code

So our assembly line now looks like: `AST -> AST` and takes the form of a collection of `defmacro`s.

## Structure of a BlockyTalky Macro
A blockytalky macro's purpose is to abstract away interacting with the [[UserState and Runtime System]]. They are found in `blockytalky/lib/blockytalky/lang/dsl.ex`

So they generally have the same form:
<pre><code>
# Pattern matches on an AST and returns an AST using quote do .... end
defmacro myMacro(param1, param2, ..., do: body) do
  # When the student code is compiled (but not yet run) you can do stuff here in the DSL context
  quote do
    #this is the code that is going to replace whatever myMacro was
    # Interact with the runtime system when the student code is run, etc.
    # Interact with the rest of the language compiled so far using Module.get_attribute and Module.put_attribute outside of a function
    # or use var!() if inside of a function
    # use unquote(body) to recursively inject the code the macro was wrapping
  end #returns the AST as generated inside of the quote do ... end
end
</code></pre>

What this code does is that anytime the compiled code that is using Blockytalky.DSL encounters a macro, it replaces its insides with the insides returned by turing the `quote do ... end` into an AST.
# Modifying or altering the system