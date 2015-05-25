# Monkey JS
Define namespaces for implementation of simple components. This project is ideal create a simple javascript framework for building applications.

## Create component
You must first create your operating html of your component. Do the mapping of all the tags you will need. Example:

```html
<div data-component="my-example-color"></div>
```

The name defined in **data-component="my-example-color"** is the name of the constructor function. The naming rule in the component creation in the marking is the spinal-case.

## Create attributes
You can add attributes to your component using the **data-name="value"** in the main element of the own component. example:

```html
<div data-component="my-example-color" data-color="blue"></div>
```

The created attribute is automatically incorporated into your component.