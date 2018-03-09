# NgFormGenerator Wiki
## About
NgFormGenerator is an npm package for Angular 2+ projects which can be used to create forms from JSON objects.
You can also create your form from code using the models that this package provides.
## Installation & dependencies
To install NgFormGenerator use the following command:
```npm
npm install --save vg-form-generator
```
Alongside vg-form-generator, the following dependencies will be installed.
```npm
npm install --save font-awesome
npm install --save @ng-bootstrap/ng-bootstrap
npm install --save bootstrap@^4.0.0
```
Furthermore, you need to add bootstrap and font-awesome into your project.
Add the following import statements at the top of your app/styles.css file.
```css
@import "~bootstrap/dist/css/bootstrap.min.css";
@import "~font-awesome/css/font-awesome.css";
```

Next you need to import the module into your app.module.ts.
```typescript
import { VgFormGeneratorModule } from 'vg-form-generator';
// other import statements

@NgModule({
  declarations: [
    AppComponent
    // your other components
  ],
  imports: [
    BrowserModule,
    VgFormGeneratorModule
    // your other modules
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```
