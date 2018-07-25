#### Steps to add component

 1. Create a module using 
 `ng generate module [name]`
 
 2. Go to *app.module.ts* 
 -  import the module

	`
     import { module-name } from './module_path' `
     
-  declare the module in 
	 
    `
    @NgModule({  imports: [ module-name ]})
  `
  
3. Setup routing in newly created module.

   File name :` module_name-routing.module.ts`
 inside newly created module folder and import components of that module
```
import { Module-NameComponent } from './Module-Name.component';

const routes: Routes = [
  { path: 'Module-Name', component: Module-NameComponent},
];

```
4. Import the route module created above in `module-name.module.ts` and in **declarations** array

5. Import header in newly created module.ts and component.ts

 `module.ts` : 
`import { CoreModule } from '../core/core.module';`

`module_name.html` : `<app-header></app-header>`

**Note** module_name/Module_Name refers to the name of newly created module
