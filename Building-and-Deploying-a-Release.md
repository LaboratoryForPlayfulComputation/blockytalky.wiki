You only need to run these steps if you are building a new release. To install or upgrade from a [prebuilt release](https://github.com/tufts-LPC/blockytalky_elixir/releases/latest), use the instructions on the readMe: also posted: [[Installing BlockyTalky on a Clean Pi]]
# Files you will care about:

- `blockytalky/rel/relx.config`
- `blockytalky/mix.exs`

# Step 0) Environment

!Should Only need to do once!

This step should take around ~15 minutes (sometimes brunch takes a bit to install on a vm)

- Make sure you have brunch installed: `which brunch`. If not, install it with `sudo npm install -g brunch`.
- Make sure you have the Arm version of erlang (>= 18.1) (it is bundled in this repo as erlang.tar.gz).
- Edit `blockytalky/rel/relx.config` so that it is pointing at the un-tar-ed version of the Arm erlang (which you have untarred to some location on your dev environment.
- Make sure you have the phoenix mix commands installed: `sudo mix archive.install https://github.com/phoenixframework/phoenix/releases/download/v0.14.0/phoenix_new-0.16.0.ez`
- Make sure the mix dependencies in your build environment are up to date
  - `sudo mix deps.get && sudo mix deps.update --all`

# Step 1) updating the version number

This step should take 1 minute

in `blockytalky/mix.exs`, update the version number. 
- If this is an incremental release, updated the last number. eg 0.1.1 -> 0.1.2
- If this is a release that may be incompatable with some previous release or requires environmental changes (editing start up, new system dependencies) change the middle number and set the last number to 0. eg 0.1.1 -> 0.2.0.
- If this release brings us out of beta, or into a new market (new system supported, commercial release, etc). change the first number and set the second and third numbers to 0. eg 0.1.1 -> 1.0.0
- If you are fixing a previous release (hotfix), do not change the number, but make a special step listed in Step 2**.

# Step 2) Building the release

This step should take ~2 minutes

### Short Version

- make sure the code compiles: `MIX_ENV=prod mix compile`
- run the mix task to make a build in rel/blockytalky/releases/#.#.#: `mix blockytalky.release`

### Step by Step and Details (if you need them)

In the `blockytalky/` directory, run the following commands:
- `brunch build --production` # this compiles the EMScript 6 js into plain-old js and the SCSS/SASS into CSS
- `MIX_ENV=prod mix phoenix.digest` # this packages up the compiled static assets into tar.gz for compact/fast deployment
- `MIX_ENV=prod mix release --verbosity=verbose` #this compiles all libraries and your code and makes a new release in the `blockytalky/rel/` directory

In one helpful copy-paste:
<code><pre>
brunch build --production && MIX_ENV=prod mix phoenix.digest && MIX_ENV=prod mix release --verbosity=verbose
</pre></code>

**If you are not using a new release number, I advice to `rm -rf` (delete) the directory in releases that contains the release of the same number. sometimes `sudo mix release.clean` works. If you want to delete all releases and start fresh, just delete the `blockytalky/rel/blockytalky` folder. It won't hurt anything.

Notes: This will use the "compile time" configuration located in `blockytalky/config/prod.exs` and `blockytalky/config/config.exs` AND the run-time configurtation `blockytalky/config/blockytalky.schema.exs` and `blockytalky/config/blockytalky.conf`

Make sure there is a runtime config entry in the schema for everything you want from the compile time config or else it may not be hooked up at runtime.

# Step 3) Deploying a release

This step takes as long as it takes to put the tarball on the raspberry pi (~5 minutes)

Helpful link: https://exrm.readme.io/docs

Grab the tarball in `blockytalky/rel/blockytalky/releases/<version number>/blockytalky.tar.gz` and then follow the appropriate path below:

## [[Installing BlockyTalky on a Clean Pi]]

## Upgrade:
-  drop the tarball in `/opt/blockytalky`
- `sudo tar -xvzf blockytalky.tar.gz`
-  update the config in `/opt/blockytalky/releases/<version_number>/blockytalky.conf
  - if the config keys have not changed since the previous release, you can just copy it over.

Please update and tag master with the release number and then add the blockytalky.tar.gz to the release tag under the github releases tab. Thank you!



