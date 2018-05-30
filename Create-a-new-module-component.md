#### Steps to add component

 1. Create a module using 
 `ng generate module [name]`
 
 2. Go to *app.module.ts* 
 -  import the module

	`
     import { module_name } from './module_path' `
     
-  declare the module in 
	 
    `
    @NgModule({  imports: [ module_name ]})
  `
  
3. Setup routing in newly created module.
