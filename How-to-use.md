![ktf](https://camo.githubusercontent.com/b27b8592d9961bb27414a9823bc6896a4e8a98c3/687474703a2f2f7765622e616c73612e6f72672f696d616765732f636f6e74656e742f706167656275696c6465722f4b54465f4c6f676f2e6a7067).

General Commands:

	update or u           - update ktf
	show modules or showm - show modules installed
	use                   - choise a module
	show options or sop   - show options of module 
	set                   - set up a parameter
	run or r              - starts module
	back or b             - backing or return to last Location.
	exit or e             - exit.
	clear                 - clear screen.
	save                  - Save Variables.	

#ktf.console
	
	is file contain a menu of all modules installed, you can surf among them using General commands.

#ktf.linker:

	for run modules with parameter diretly.
	
	python ktf.linker.py -m category/module -h <> Show parameter enables for that module
	python ktf.linker.py -m category/module -t PARAMETER <> the module is launch with parameter

	EXAMPLES;	

	./python ktf.linker.py -m web/whois -h
	
	OUTPUT-------------------------------------------------
	 python ktf.linker -m web/whois -t target.com -p 80

	 -t [target]  IP or DNS target 
	 -p [port]    Port target
	-------------------------------------------------------

	./python ktf.linker.py -m web/whois -t google.com -p 80
	
	OUTPUT-------------------------------------------------
	Module working...
	-------------------------------------------------------

#ktf.run

	for run module diretly with ktf.run.py file
	if you want use a module without surf much -.-! you can use it
	
	python ktf.run.py -m category/module 

	EXAMPLES;	

	./python ktf.run.py -m web/whois 
	./python ktf.run.py -m net/lanlive
	./python ktf.run.py -m mc/i  
