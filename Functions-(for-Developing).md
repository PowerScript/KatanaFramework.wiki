Katana have [Functions](https://github.com/PowerScript/KatanaFramework/blob/master/core/Function.py) for build of modules or tools.
for use this function you have added the next lines:
> from core.Function import FUNCTION_NAME

### isLive(Target,Port)
isLive function is for pinging a target, if is alive return `True` or `False` if is dead, you can use in your module so: 
`isLive(192.168.1.1,80)`
### start_monitor(Interface)
start_monitor function is for start monitor mode in interface, you can use in your module so: 
`start_monitor(wlan0)`