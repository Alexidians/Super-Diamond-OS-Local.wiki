this is a documentation about the OS API. here you will learn how to reload the user's shortcuts right from your app.

to reload the shortcuts. we use this simple statement:
parent.loadShortcuts()

you see that we use parent. its cause as the app is iframed. you will need to use parent. to access the os window object.
you can see we use the function loadShortcuts() of the os window object. and theres no parameters. the only thing i think i should tell you is why its called "loadShortcuts" not "reloadShortcuts". thats as its firstly used to load. but it mostly isnt used by the os automatically. so thats why.

and thats it for Reloading Shortcuts.