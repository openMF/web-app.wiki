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

   File name :` module_name-routing.module.ts`
 inside newly created module folder and import components of that module
4. Import the route module created above in `module_name.module.ts`
