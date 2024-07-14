this is a documentation about the OS API. here you will learn how to open other apps right from your app.  

to open a app. we use this simple statement:  
`var systeminfowin = parent.openApp("SystemInfo", "php/index.html")`

you see that we use parent. its cause as the app is iframed. you will need to use parent. to access the os window object.  
you can see we use the function. openApp() of the os window object. and we provide "SystemInfo". it is the id of the app to open. and we also provide "php/index.html". which is the path of the file to open for app. it is optional. and defaults to "index.php". and we set the return value of it to systeminfowin variable. the function returns the window object of the apps iframe.  

and thats it for Opening Apps.