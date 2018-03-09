## Form properties
NgFormGenerator uses recursion in order to generate the entire form based on your JSON or FormModel object.
The entry point for the form is a component with the selector ```html <vg-form></vg-form>``` which takes a VgFormModel as an input.
```html
<div class="container">
  <div class="row">
    <div class="col-md-10 offset-md-1">
      <vg-form [model]='formModel'></vg-form>
    </div>
  </div>
</div>
```