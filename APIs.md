Katana have Functions for build of modules where you can integrate directly in your code without need of instance it. if you want use a API please read below:


### NET.CheckConnectionHost(defaulthost, defaultport, timeout)
this function is for pinging a target, if is alive return `True` or `False` if is dead, you can use in your module so: 

`NET.CheckConnectionHost(www.google.com, 443, 5)`

...