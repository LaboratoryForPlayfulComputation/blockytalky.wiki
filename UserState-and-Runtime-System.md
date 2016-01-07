TODO
# Purpose
To load, compile, and execute the given Blockytalky.UserCode programs, and call their respective init and loop messages. Also handles polling any state dependent information such as Hardware Values for use in both UserCode programs and the GUI.
# Structure

## State

`Blockytalky.UserState` is a [[GenServer]] that exposes an API for manipulating the state of a user program. The state can be seen in the `defstruct` that defines the `%Blockytalky.UserState{}` structure. A quick rundown of this state is:

- message queue
  - an ordered list of messages pulled from the CommsModule API
  - pops messages off when accessed
- port_values
  - a map of hardware port ids to an ordered list of tuples of the form `{iteration_number, value}`.
  - this is how the [[FRP]] style of BlockyTalky is implemented, when_sensor compares the most recent iteration to the previous one
  - e.g. %{"PORT_1" => [{100, 255}, {99, 230}, ... ]}
  - while only a list of size 2 is "needed" for future analytical or data science operations a history might be important, so currently a hw config of ~15 ports can run with a history of ~1,000 samples. 
- var_map
  - has the form %{"var_name" => [{iteration_num, value}]}
  - a similar [[FRP]] style of history for the variables of the user program and certain system variables
- user_code
  - the string representation of the currently loaded `Blockytalky.UserCode` program
- upid
  - the pid of the currently running init-loop UserCode program
  - [relevant code](https://github.com/LaboratoryForPlayfulComputation/blockytalky/blob/master/blockytalky/lib/blockytalky/user_state.ex#L51-L57)
  - nil if no program is running
- l
  - short for "loop num"
  - represents the current iteration number
- init_funs and loop_funs
  - unordered lists of the functions that get called in the init/loop phases of the upid UserCode program, respectively.
  - created from the code gen of the top level macros from Blockytalky.DSL

## API Calls
UserState offers API calls to upload, run, and stop the UserCode program. Currently upload only modifies the string stored in state, run compiles and executes the string and manages the result in the upid, and stop kills and nils the upid. On upload, the API stores the code uploaded into a file on the user system at a location specified in the config.

UserState offers the runtime APIs that Blockytalky.DSL consumes with its macros to interact with the runtime system. This includes:
- dequeuing messages
- getting and setting user (and system) vars 
- getting polled hw sensor values
- apply
  - apply is used for the "when/while_*" macros specifically for sensor hardware (port_values)
  - it takes an arity-3 function, a port_id, and a value
  - it then applies the function to the args: the latest value of that port, the previous value of that port, and the passed in value of that port.
  - this is so we can generically apply comparison functions (<, >, ==, etc.) to the "Port itself" as an API and not have junk in our DSL code gen.
- loop
  - this is the "clock" that synchronizes:
    - sleeping for the appropriate time (longer if code is not running so it doesn't burn hardware)
    - update_state
    - messaging the upid program to tell it to run an iteration of its loop
    - updating the loop count
- update_state
  - this is the aggregation of
    - checking if a particular hw feature is enabled (BrickPi, GrovePi, etc.)
    - and if so, polling any actively registered sensors
- init / start_link
  - on boot, the genserver loads the latest stored user code file if one exists. It would also be the job to load sensor and music sample configuration at this time.

## Message Handlers

All the handlers are literally just pattern matching on commands to mutate state.
Handle_call returns a value and is synchronous
Handle_cast is fire-and-forget and is asynchronous.

All of the message