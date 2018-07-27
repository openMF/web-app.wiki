#### Follow the following steps to generate a new component:

 1. Open the terminal and run the command: `ng generate component component-name`
 
 2. Navigate to the required module *module-name.module.ts*:
 
  - import the component `import { ComponentName } from './component-path.component' `
     
  - declare the module in declarations array `@NgModule({  declarations: [ ComponentName ]})`