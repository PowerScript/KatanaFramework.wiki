# Template Script
`

    # This module requires katana framework 
    # https://github.com/PowerScript/KatanaFramework
    
    # :-:-:-:-:-:-:-:-:-:-:-:-:-:-:-:-:-: #
    # Katana Core import                  #
    from core.KatanaFramework import *    #
    # :-:-:-:-:-:-:-:-:-:-:-:-:-:-:-:-:-: #
    
    # LIBRARIES
    
    # END LIBRARIES
    
    # INFORMATION MODULE
    def init():
    	init.Author             ="Anon"
    	init.Version            ="1.0"
    	init.Description        ="My module descriptor."
    	init.CodeName           ="Category/Name"
    	init.DateCreation       ="Day/Mount/Year"     
    	init.LastModification   ="Day/Mount/Year"
    	init.References         =None
    	init.License            =KTF_LINCENSE
    	init.var                ={}
    
    	# DEFAULT OPTIONS MODULE
    	init.options = {
    		# NAME       VALUE                RQ     DESCRIPTION
    		'parameter1':["127.0.0.1"       ,True  ,'ShortDescription'],
    		'parameter2':["8070"            ,True  ,'ShortDescription']
    	}
    	return init
    # END INFORMATION MODULE
    
    # CODE MODULE    ############################################################################################
    def main(run):
    	
    	print init.var['parameter1'] + init.var['parameter2']
    
    # END CODE MODULE ############################################################################################


`

the modules in Katana have a structure and they must follow certain rules, for create a new module follow the begin steps:

1. Copy the template into a empy file named with .py extention
2. Edit the information session with your data where
* _Author_ is Author Name(me).
* _CodeName_ is the category name followed of / and after the codename Example: web/web.status
* _DateCreation_ Current Data
* _LastModification_ is Last Modification module
* _References_ is Links or emails. Example: "anon@archive.org" #Use quotation marks
* _License_ is Licence link. Example: "www.example.org/License" #Use quotation marks
* _var_ is reserved, no modify
3. Set the options as follows `parameter-name : default value ,Required , Short Description`
Example:

    'parameter1':["8070"            ,True  ,'ShortDescription']

for default parameter you can use any variable defined [here.](https://github.com/PowerScript/KatanaFramework/blob/master/core/Default.py)

4. Coded you module use the init.var['parameter-name']. Example: print init.var['parameter1']
 
if you need use libraries you must add the library session also you can use [APIs](https://github.com/PowerScript/KatanaFramework/wiki/APIs).

5. Import the module use `ktf.ktf --import-module path_the_filename.py`