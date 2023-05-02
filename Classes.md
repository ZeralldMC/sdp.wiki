# SDP Classes usage

To use classes, you need to know how they are identified. An SDP class starts with a "$" character and in addition to numbers and letters, there are also underlines for spaces. 
An example of such a class:
`$my_awesome_class`

## Styles

The sdp mostly uses short form styles, but that doesn't mean you can't use normal CSS styles (just why?). SDP uses mega abbreviated styles, for example: **width = cw**, **height = ch**, **background = bg** and so on.
You can find the whole list of "aliases" at the end of the [docs](https://dev.yurba.me/cl/sdp/docs/#shorthands)

## Usage

The usage is almost the same as the original CSS. Example of using styles in a SDP file:
`$my_class(
 cw: 100%;
 hw: 20%;
)`
This is the standard use of styles. We can also **insert slightly different values instead of percentages** - see below

## Unrepeatable patterns
Uncommon patterns are parameters in styles that are usually inserted as words that contain the characters **"--"** at the beginning. As you might guess, they replace one or more parameters that will then be visible at the point where the template is used when the code is rendered. You can see all the templates [here](https://dev.yurba.me/cl/sdp/docs/#shorthandprop)

An example of the use of such templates:
<br>
_Example when you want to set the same width as the height_<br>
`$class(cw: 100%; hw: --width;)`<br>

_It works the same way with height_<br>
`$class(cw: --height; hw: 100%;)`<br>

_The template can substitute some values for you, which take a long time to write (like in bootstrap)_<br>
`--fill` = -webkit-fill-available<br>
`--tiny-bs` = box-shadow: #00000050 0px 0px 5px 0px<br>
`--big-bs` = box-shadow: #00000060 0px 0px 15px 0px<br>
...

You can also create your own templates - **see the following wiki**