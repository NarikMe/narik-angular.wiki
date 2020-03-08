# Migration From Version 2  to Version 3


## To migrate from **Narik** V 2 to version 3 :

1. update all dependencies' version
2. change Narik dependencies from ```narik-```  format to ```@narik/``` format.
(All Narik Packages Moved to @narik scope.)
* In package.json file.
* In all source files ( import ... from "")
* In  angular.json (styles)
* In extra-webpack.config.js
* In ts.config ('paths' section (if you have))

3. add ```"aot":true```  to angular.json






