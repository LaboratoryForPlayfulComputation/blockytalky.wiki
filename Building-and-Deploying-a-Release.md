You only need to run these steps if you are building a new release. To install or upgrade from a [prebuilt release](https://github.com/tufts-LPC/blockytalky_elixir/releases/latest), use the instructions on the readMe: also posted: [[Installing BlockyTalky on a Clean Pi]]
# Files you will care about:

- `blockytalky/rel/relx.config`
- `blockytalky/mix.exs`

# Step 0) Environment

This step should take around ~15 minutes (sometimes brunch takes a bit to install on a vm)

- Make sure you have brunch installed: `which brunch`. If not, install it with `sudo npm install -g brunch`.
- Make sure you have the Arm version of erlang (it is bundled in this repo as erlang.tar.gz).
- Edit `blockytalky/rel/relx.config` so that it is pointing at the un-tar-ed version of the Arm erlang dist (which you have untarred to some location on your dev environment.
- Make sure you have the phoenix mix commands installed: `sudo mix archive.install https://github.com/phoenixframework/phoenix/releases/download/v0.14.0/phoenix_new-0.14.0.ez`

# Step 1) updating the version number

This step should take 1 minute

in `blockytalky/mix.exs`, update the version number. 
- If this is an incremental release, updated the last number. eg 0.1.1 -> 0.1.2
- If this is a release that may be incompatable with some previous release or requires environmental changes (editing start up, new system dependencies) change the middle number and set the last number to 0. eg 0.1.1 -> 0.2.0.
- If this release brings us out of beta, or into a new market (new system supported, commercial release, etc). change the first number and set the second and third numbers to 0. eg 0.1.1 -> 1.0.0
- If you are fixing a previous release (hotfix), do not change the number, but make a special step listed in Step 2**.

# Step 2) Building the release

This step should take ~10 minutes

In the `blockytalky/` directory, run the following commands:
- `sudo mix deps.get` # this makes sure that libraries are up to date.
- `sudo brunch build --production` # this compiles the EMScript 6 js into plain-old js and the SCSS/SASS into CSS
- `sudo MIX_ENV=prod mix phoenix.digest` # this packages up the compiled static assets into tar.gz for compact/fast deployment
- `sudo MIX_ENV=prod mix release --verbosity=verbose` #this compiles all libraries and your code and makes a new release in the `blockytalky/rel/` directory

**If you are not using a new release number, I advice to `rm -rf` (delete) the directory in releases that contains the release of the same number. sometimes `sudo mix release.clean` works. If you want to delete all releases and start fresh, just delete the `blockytalky/rel/blockytalky` folder. It won't hurt anything.

Notes: This will use the "compile time" configuration located in `blockytalky/config/prod.exs` and `blockytalky/config/config.exs` AND the run-time configurtation `blockytalky/config/blockytalky.schema.exs` and `blockytalky/config/blockytalky.conf`

Make sure there is a runtime config entry in the schema for everything you want from the compile time config or else it may not be hooked up at runtime.

# Step 3) Deploying a release

This step takes as long as it takes to put the tarball on the raspberry pi (~5 minutes)

Helpful link: https://exrm.readme.io/docs

Grab the tarball in `blockytalky/rel/blockytalky/releases/<version number>/blockytalky.tar.gz` and then follow the appropriate path below:

## Fresh Deploy:

- make a new directory: `sudo mkdir /opt/blockytalky`
- put the tarball in that directory
- untar the tarball `tar -xzvf blockytalky.tar.gz`
- set config settings in /opt/blockytalky/releases/<version number>/blockytalky.conf
- make sure appropriate system resources are available. 
    - to set sonic pi to start on boot, add `@sonic-pi` to `sudo nano /etc/xdg/lxsession/LXDE-pi/autostart` and use `sudo raspi-config` to boot into desktop mode (sonicpi is a gui application)
- add `/opt/blockytalky/bin/blockytalky start` to your start script. the blockytalky executable can take other commands, run it with no args to see them. blockytalky must be run by root or with sudo for brick pi and grove pi to work

## Upgrade:

- make a new directory `sudo mkdir /opt/blockytalky/releases/<new version number>/`
- drop the tarball in that directory
- run `sudo /opt/blockytalky/bin/blockytalky upgrade "<new version number>"`
    - e.g. `sudo /opt/blockytalky/bin/blockytalky upgrade "0.2.2"`
- make sure /opt/blockytalky/bin/blockytalky has the correct blockytalky version (there was a bug in exrm that sometimes doesn't update it automatically. this file is just a shell script so you can edit it with any text editor.)
- set config settings in /opt/blockytalky/releases/<version number>/blockytalky.conf. For synth, change the supported hardware to none then reboot the system

