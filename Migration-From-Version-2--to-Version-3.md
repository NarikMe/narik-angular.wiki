# Migration From Version 2  to Version 3


## To migrate from **Narik** V 2 to version 3 :

- update all dependencies' version
- change Narik dependencies from ```narik-```  format to ```@narik/``` format.
(All Narik Packages Moved to @narik scope.)
-- In package.json file.
-- In  angular.json (styles)
-- In extra-webpack.config.js
-- In ts.config ('paths' section (if you have))

- add ```"aot":true```  to angular.json






