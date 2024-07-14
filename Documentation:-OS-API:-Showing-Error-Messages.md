this is a documentation about the OS API. here you will learn how to show error message popups right from your app.  

to show a error message. we use this simple statement:  
`parent.ErrorMessage("An Error Accoured")`

you see that we use parent. its cause as the app is iframed. you will need to use parent. to access the os window object.  
you can see we use the function ErrorMessage() of the os window object. and we provide "An Error Accoured". it is the message to show in the error popup.

and thats it for Showing Error Messages.