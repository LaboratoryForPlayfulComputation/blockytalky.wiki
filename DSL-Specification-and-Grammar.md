TODO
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
# Adding a macro / function
# Modifying or altering the system