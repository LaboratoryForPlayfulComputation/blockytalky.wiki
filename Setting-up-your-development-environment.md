# Pre-reqs

- erlang
- elixir
- npm  

If you are using Ubuntu, then the current version of node and npm are outdated. Once you've done a `sudo apt-get install` for all of the dependencies above, follow these steps:  
* `sudo apt-get purge nodejs npm`  
* `curl -sL https://deb.nodesource.com/setup | sudo bash -`  
* `sudo apt-get install -y nodejs`  

You may install these in a linux or Mac environment, but if you have Vagrant, ChefDK, and Virtual box (or VMWare) installed, you can:
- clone the repo
- install the following vagrant plugins
    - vagrant-berkshelf (>= 4.0.4)
    - vagrant-share (>= 1.1.3, system)
    - vagrant-triggers (>= 0.5.0)
    - vagrant-vbguest (>= 0.10.0)
- run `vagrant up` from the root directory of the repo.

# Getting Started

If using the vagrant virtual machine cd to `/vagrant/blockytalky/` otherwise, if on your host machine, then clone the repo at `git clone https://github.com/LaboratoryForPlayfulComputation/blockytalky && cd blockytalky/blockytalky`, then follow the remaining steps:

- `mix local.hex`
- `mix deps.get` 
- `sudo npm install -g brunch`
- `npm install`
    - You may have to do this several times to get the node_modules to install correctly / in the correct order. Specifically `brunch-sass` has issues. use `npm list` to see if you are done or if any modules have errors. It might help to `rm -rf` the `node_modules` directory and restart `npm install` if you continue to have issues. 
    - If in a vagrant VM from _windows_ host machine, make a softlink from node_modules to some other directory on your vm because the windows filesystem can't go deep enough for the node_modules path names. `mkdir ~/node_modules && ln -s ~/node_modules node_modules`


# Commands

from the `blockytalky/blockytalky/` directory:

*Note*: leave off the sudo in the all of the commands in this document if using a Mac.

- `sudo iex -S mix phoenix.server` runs the webserver (by default, on port 4000) and then gives you an `iex>` repl.
- `sudo iex -S mix` runs just the backend code (no webserver / Phoenix.Endpoint). Useful if you want to debug something but don't want to compile the js / css using brunch.
- `sudo mix fileLogging` sets up a syslog /var/log/blockytalky.log for you for development (only for ubuntu / debian systems or vms).
  
  
# Enabling Sound  
BlockyTalky currently runs SonicPi in the backend to produce sound. Anything past SonicPi v2.6 is incompatible 
with BlockyTalky, but the downloads for those versions can be found here:  
* Disk image for Mac users: http://sonic-pi.net/files/releases/v2.6.0/
* Source code for Linux users: https://github.com/samaaron/sonic-pi/releases/tag/v2.6.0

