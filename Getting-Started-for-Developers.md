README -- preliminary instructions
# Pre-reqs

- erlang
- elixir
- npm

You may install these in a linux or Mac environment, but if you have Vagrant, ChefDK, and Virtual box (or VMWare) installed, you can:
- clone the repo
- install the following vagrant plugins
    - vagrant-berkshelf (>= 4.0.4)
    - vagrant-share (>= 1.1.3, system)
    - vagrant-triggers (>= 0.5.0)
    - vagrant-vbguest (>= 0.10.0)
- run `vagrant up` from the root directory of the repo.

# Getting Started

- clone the repo `git clone http://github.com/tufts-lpc/blockytalky_elixir`
- `cd blockytalky_elixir/blockytalky`
- `mix local.hex`
- `mix deps.get` 
- `npm install`
    - You may have to do this several times to get the node_modules to install correctly / in the correct order. Specifically `brunch-sass` has issues. use `npm list` to see if you are done or if any modules have errors. It might help to `rm -rf` the node_modules directory and restart `npm install` if you continue to have issues. If in a VM from windows, make a softlink from node_modules to some other directory on your vm because the windows filesystem can't go deep enough for the node_modules path names.

# Commands

from the `blockytalky/` directory:

- `sudo iex -S mix phoenix.server` runs the webserver and then gives you an `iex>` repl.
- `sudo iex -S mix` runs just the backend code (no webserver / Phoenix.Endpoint). Useful if you want to debug something but don't want to compile the js / css using brunch.
- `sudo mix fileLogging` sets up a syslog /var/log/blockytalky.log for you for development (only for ubuntu / debian systems or vms).


