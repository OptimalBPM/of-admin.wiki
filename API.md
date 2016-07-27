Welcome to the admin-ui API documentation!
This is the backend of the admin-ui plugin. 
_For the rest of the API of the pure Optimal Framework backend, see https://github.com/OptimalBPM/of/wiki/API_

##broker_control
Sends a message to the broker, can be "stop" or "restart"
##get_peers
Returns a list of all registered(logged in) peers
##initialize_admin_plugins
_(alias admin/admin_init.ts)_  
Generates a typescript file with initialisation code for the admin UI.  
_Deprecated: Will become a function in a hook file instead_ 
##initialize_admin_menu
_(alias admin/admin_menus.json)_  
Generates a json with a list of menu items for the admin UI.  
_Deprecated: Will become a function in a hook file instead_ 
##initialize_admin_systemjs
_(alias admin/admin_jspm_config.js)_  
Generates a SystemJS intialisation file.  
_Deprecated: Will become a function in a hook file instead_
 
##get_broker_environment
Returns a structure with the environment of the broker.