# _**ktf.console**_
Katana Framework use commands for execute specific task as set values or execute functions, the below is table of commands of katana.
# Commands
|Command|Quick Command|Description|
-------|---------|-------|
show modules|showm|Show modules 
show options|sop|Show options module
show full options|sfop|Show full options module
use|use|Use module 
getinfo|getinfo	| Show information of module
set|set	|Change valor of a parameter
back|back|Backing or return
run|run|run Module
update|u|Update framework
exit|x|Exit of framework
help|h|Show help
clear|c|Clear screen
s::|s::|Save Variable
x::|x::|Execute System Commands
f::|f::|Execute Functions
## Functions
the function are task of framework where the user can execute in anytime, for execute this task he call with the command `f::`  

|Name|Parameters|Description|
----|----------|-----------|
get_aps()|Interface, timeout|Scan Access point's
get_interfaces()|None|Get Network Interfaces
get_monitors_mode()|None|Get Monitor Interfaces Wireless
start_monitor()|Interface|Start Monitor Mode in Interface
get_local_ip()|None|Get local IP
get_external_ip()|None|Get External IP
get_gateway()|None|Get Gateway/Router IP

### USE
     f::Functions(Parameters)   <-->  f::get_aps(mon0,10)
     f::Functions               <-->  f::get_local_ip
# _**ktf.run**_
is a module that allows us to call modules directly without using ktf.console.
`ktf.run -m Code/name`