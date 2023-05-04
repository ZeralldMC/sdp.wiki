<br>
<div align="center">
<img width="100" src="https://dev.yurba.me/cl/sdp/assets/sdpscript.svg">
<h1>SDP Scripts</h1>
</div>
<br>

We made scripting in SDP so that it would be possible to dynamically change the elements on the page or use scripts as something else, honestly we have not figured it out. 

To write your first script, you need to know what "eternal variables" aka "immutable variables" are, because scripting can only be done in a script element, for now.  

And so, let's create our first script:

`_script( ADD: tag-body; ADD-CONTENT: tag-body, "h1 => Hello world!"; )`

If you don't understand what I wrote here, then you need to read more or less detailed documentation about the types and values of the SDP scripting language. The documentation is [here](https://dev.yurba.me/cl/sdp/docs/#classes-scripting)

By the way, if you thought the SDP script wasn't that easy to use, you don't think so. But it is necessary in order to separate the script values. Maybe in the future this will be fixed somehow. 

## Variables

The SDP scripting language (commonly called SDPS) has variables that are used globally. You can find a list of them at the beginning of the explanation of scripting in the documentation, which I have already pasted above. 

Variables are written only in curly braces, this makes them easier to identify. You can't change them in any way, but you can probably create your own variables and change existing ones in the future. 

Have fun scripting!