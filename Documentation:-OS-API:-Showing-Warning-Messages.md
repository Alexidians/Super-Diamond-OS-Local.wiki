this is a documentation about the OS API. here you will learn how to show warning message popups right from your app.  

to show a warning message. we use this simple statement:  
`parent.WarningMessage("You don't have the app PythonDebug installed. the python debugger is disabled.")`

you see that we use parent. its cause as the app is iframed. you will need to use parent. to access the os window object.  
you can see we use the function WarningMessage() of the os window object. and we provide "You don't have the app PythonDebug installed. the python debugger is disabled.". it is the message to show in the warning popup.

and thats it for Showing Warning Messages.