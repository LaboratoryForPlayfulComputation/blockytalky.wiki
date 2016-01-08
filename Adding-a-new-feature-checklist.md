Todo
- Add what to do if yes is an answer to the questions. Right now I just have the questions, but that alone might be a little helpful until I write more tutorials.

# Purpose
This checklist is to help you determine what you need to know how to do to add your new feature to BlockyTalky. Your feature may not need all of these things. This list will work from "the top down" meaning from what the client sees -> to the what the server does -> to what the hardware or drivers do.

# Checklist
## Client
Does my feature involve blocks?

- You may answer yes if
  - you are editing existing blocks
    - how they look
    - how they fit together with other blocks
    - the text DSL code they generate
  - you are modifying/adding the toolbin categories or examples
  - you are adding new blocks

Does my feature involve editing the BlockyTalky webpage GUI?

- You may answer yes if
  - your feature is not tied to the code the student is going to write but rather the representation of part of the runtime system (e.g. hardware, music) or integration with the blockytalky environment (e.g. coder, system)
  - your feature is cosmetic or style oriented
  - your feature needs to notify the user when something happens

## Language

Does my feature involve adding new language constructs to the textual DSL

- You may answer yes if
  - You added a new block that connects to a new API
  - You added a new block that connects to an existing api in a new way

Does my feature involve modifying an existing language construct

- You may answer yes if
  - You want an exiting block to connect to a different API than the one it currently does

## Runtime and Channels

Do I need to modify the runtime for my feature?
- You may answer yes if
  - You need to keep track of a new type of _thing_ for the user's program that isn't already represented in the UserState defstruct. 
    - e.g. you have a new type of callback that isn't an init or loop function
    - e.g. users can now load a database or something and it doesn't fit into the var_map or the value_map (hardware)

Do I need to modify an existing channel?
- You may answer yes if
  - You need to notify connected clients of the runtime doing something and it doesn't fit into the categories of existing message types handled by app.js and the channels

Do I need to add a new channel?
- You may answer yes if
  - you added a new visualization of messages to app.js for a new category and need to pipe data from the runtime system to that visualization. Current visualizations are system messages (top-left toast) and comms messages (top-right toast).
  
## APIs, Supervisors and GenServers

Do I need to add a new API?
- You may answer yes if
  - you are supporting a new driver, hw, or software connection (a new family of sensors, a new external api to call, etc.)

Do I need to modify an existing API?

Do I need to modify an existing GenServer?

Do I need to write a new GenServer?

Do I need to modify an existing Supervisor?

Do I need to write a new Supervisor?

Do I need to modify blockytalky.ex?

## Drivers and System Configuration

Do I need to write new drivers in elixir?

Do I need to write new drivers in another language?

Do I need to check for drivers in the environment (raspberry pi / OS) that I am running on?

Do I need to modify the RuntimeUtils?

Do I need to add a compile time config to config.exs, dev.exs, or prod.exs?

Do I need to modify blockytalky.schema.exs or blockytalky.conf?