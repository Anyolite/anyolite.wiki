Essentially, there are three common scenarion, in which Anyolite might be used:

* Using Anyolite in a completely new project
* Using Anyolite in your existing project
* Using Anyolite in a project of somebody else

Depending on which scenario, the integration of Anyolite might become trivial or a bit more complicated (in descending order). Make sure to read these in order, since understanding the trivial scenario is helpful for understanding the more complex ones.

## Using Anyolite in a completely new project

Here, the integration of Anyolite is quite trivial, since the code can be designed with Anyolite in mind.
There are a few guidelines to respect this task (see [Code guidelines and workarounds](https://github.com/Anyolite/anyolite/wiki/Code-guidelines-and-workarounds)), but these are quite forgiving and easy to fulfill.

At the beginning of the development stage, all you need to do is to include Anyolite in the `shard.yml` file. Using `shards install` will then install Anyolite automatically.

Requiring Anyolite is then trivial:
```crystal
require "anyolite"
```
To actually use Anyolite, you need to create an interpreter context. There is a special class for this, but it is recommended to use a block:
```crystal
Anyolite::RbInterpreter.create do |rb|
  # Insert code here
end
```
At this point, the code will not do anything yet. The interpreter needs something to do. Usually, you want to wrap some modules and classes. For example, you have a module or class named `GameData`, which you want to expose to the interpreter:
```crystal
Anyolite::RbInterpreter.create do |rb|
  Anyolite.wrap(rb, GameData)
end
```
If you respect the code guidelines, this should work out of the box. Otherwise, you might get warnings or errors (in severe cases). If you want a more verbose output, you can add a `verbose: true` keyword argument to `Anyolite.wrap`.

You now have full bindings to your Crystal module in Ruby, with just these few lines!

But even then, you still need to do something with it. If you have a script file called `test.rb` in a `scripts` directory relative to your main project directory, you can execute it by calling:
```crystal
rb.load_script_from_file("scripts/test.rb")
```
from inside the interpreter block. The full Crystal code then looks like this:
```crystal
require "anyolite"

# GameData definition

Anyolite::RbInterpreter.create do |rb|
  Anyolite.wrap(rb, GameData)
  rb.load_script_from_file("scripts/test.rb")
end
```
This should be the template for your project. It is recommended to put most of your other code inside this block to avoid generating the bindings each time you want to execute a script (unless you want to reset the state of your script completely each time).

The way you handle scripts is up to you. Usually, you want to either execute a single script defining your program flow or multiple scripts at runtime, which execute simple tasks (even single codelines are completely possible). Anyolite does not restrict you there. Just use whatever approach seems best for your project.

## Using Anyolite in your existing project

## Using Anyolite in a project of somebody else