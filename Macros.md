Gollum allows the use of special Macros in your markup, for example:
```
<<AllPages()>>
```
Macros can be used throughout a Gollum wiki, no matter what markup format a page is using.

# Available Macros
The following Macros are enabled in Gollum by default.

## AllPages
* Description: Prints a list of all wiki pages.
* Syntax: `<<AllPages()>>`
* Result (example): `<ul id="pages"><li>AllPagesMacroPage</li></ul>`

# Defining your own Macros 

The Macro class is defined in [gollum-lib](https://github.com/gollum/gollum-lib). You can define your own Macros by subclassing the `Gollum::Macro` class and overriding the `render` method. For example, here is a Macro that simply prints the arguments passed to it ([taken from the gollum-lib tests](https://github.com/gollum/gollum-lib/blob/rc/test/test_macros.rb)):
```ruby
class Gollum::Macro::ListArgs < Gollum::Macro
  def render(*args)
    args.map { |a| "@#{a}@" }.join("\n")
  end
end
```
The result of `<<ListArgs(a,b)>>` will be:
```
@a@
@b@
``` 

## User defined Macros

If you have created any useful Macros yourself, please list them here or consider making a pull request to `gollum-lib`..