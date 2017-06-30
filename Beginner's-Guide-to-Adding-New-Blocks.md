this page is under development!

## About Blockly
3 Main parts:

1) The JS specification for how the block looks
2) The JS specification for the code the block generates
3) The inclusion of the block in the XML/HTML markup

## Directory Breakdown

* All JS files for our Elixir extension of blockly can be found in: [`blockytalky/web/static/vendor/elixir`](https://github.com/LaboratoryForPlayfulComputation/blockytalky/tree/master/blockytalky/web/static/vendor/elixir)
* The current convention is to separate blocks by use category. E.g. BrickPi, Messaging (networking), Music, etc.
* The XML file for specifying the block bin on the left side of the workspace can be found at: [`blockytalky/web/templates/page/blockbin.html.eex`](https://github.com/LaboratoryForPlayfulComputation/blockytalky/blob/master/blockytalky/web/templates/page/blockbin.html.eex)
  * note that the custom BT blocks are included by rendering sub-templates found in the same directory above the sep tag

## Adding to a Drawer via Preexisting Blocks
To add a new category of blocks:

* make a new html.eex template in [`blockytalky/web/templates/page/`](https://github.com/LaboratoryForPlayfulComputation/blockytalky/blob/master/blockytalky/web/templates/page/)
* add a new render entry to [`blockytalky/web/templates/page/blockbin.html.eex`](https://github.com/LaboratoryForPlayfulComputation/blockytalky/blob/master/blockytalky/web/templates/page/blockbin.html.eex)
  * if the block bin is dependent on config (HW dependent, API dependent), use an elixir eex if macro and consider adding a corresponding entry to Blockytalky.RuntimeUtils or using Application.get_env

To add a block to an existing category:

* Add the block definition to the corresponding subtemplate
* Look at existing subtemplates for examples or check out [Google Blockly Toolbox Documentation](https://developers.google.com/blockly/installation/toolbox)
* [Block Generator](https://blockly-demo.appspot.com/static/demos/blockfactory/index.html)

## Creating a New Block Type

To create a new block type, you must simply add to the corresponding elixir vendor js file, or create a new one if creating a new category.
To simplify this process, I recommend using the following [block factory](https://blockly-demo.appspot.com/static/demos/blockfactory/index.html)
[These docs are helpful as well](https://developers.google.com/blockly/custom-blocks/overview)
__Note: Please change all instances of Javascript | Python | etc.   to Elixir__

## Writing and Returning the Code Gen
When generating code, you are writing either valid elixir or BT DSL code (which is structured as valid elixir).
The code you generate can go into two places:

1) The top level of the module, as if your block is recursively called by anyone. This is for blocks like "when_*, while_*, start, repeatedly, and def*" for example:

<pre><code>
defmodule Blockytalky.UserCode do
  use Blockytalky.DSL
  
  start do
    ....
  end
  when_sensor "PORT_1" == 1 do
    ...
  end
  when_receive "hello" do
    ...
  end
end
</code></pre>

For these blocks, at then end of your `Blockly.Elixir['block name']` definition, please add the code you generated to the top level macros like: `Blockly.Elixir.macros_.push(code);`

2) For all blocks, such as those that generate the code between the do ... end of these top level blocks, simply `return [code, ORDER_BLOCKLY_TAG;]` [replacing the blockly order tag with the proper one](https://developers.google.com/blockly/custom-blocks/operator-precedence). Many times: `return code;` is sufficient.

Note: returning code for top level macros probably won't do anything weird since their blocks are typically not nested inside other blocks, thus they return code to no one.

# Debugging

At any time, if you want to test to make sure your block's code is generating proper elixir, you can print the workspace using chrome's developer tools by:
* Right clicking anywhere on the blockytalky app page and clicking inspect
* In the javascript console enter: `Blockly.Elixir.workspaceToCode(App.workspace)`
