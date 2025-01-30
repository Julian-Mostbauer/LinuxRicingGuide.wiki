# Component Builder Documentation

This guide provides an overview of how to create and use custom components with the `ComponentBuilder` class. The `ComponentBuilder` allows developers to define reusable HTML components with dynamic properties and lifecycle hooks.

---

## Table of Contents
1. [Introduction](#introduction)
2. [Creating a Component](#creating-a-component)
   - [Component Code](#component-code)
   - [Dynamic Props](#dynamic-props)
   - [Lifecycle Hooks](#lifecycle-hooks)
3. [Using the Component](#using-the-component)
4. [Error Handling](#error-handling)
5. [Example Components](#example-components)
   - [Navbar Component](#navbar-component)
   - [Example Component](#example-component)
6. [Best Practices](#best-practices)
7. [Pit Falls](#pit-falls)
---

## Introduction

The `ComponentBuilder` class is a utility for creating reusable HTML components. It allows you to define a component's structure, dynamic properties, and lifecycle hooks. Components can be placed in your HTML using custom tags or script tags with the `data-component` attribute.

Key Features:
- **Dynamic Props**: Pass data to components using `data-*` attributes.
- **Lifecycle Hooks**: Use `onMount` to execute code after the component is rendered.
- **Error Handling**: Automatically validates required props and displays errors if validation fails.

---

## Creating a Component

### Component Code
To create a component, define its HTML structure as a template string. Use `{{propName}}` to insert dynamic properties.

```javascript
const code = `
  <div>
    <h1>{{title}}</h1>
    <p>{{description}}</p>
  </div>
`;
```

### Dynamic Props
Props are passed to the component using `data-*` attributes in the HTML. For example:

```html
<example-comp data-title="Hello" data-description="This is a description."></example-comp>
```

In the component code, these props are replaced dynamically:

```javascript
const code = `
  <div>
    <h1>{{title}}</h1>
    <p>{{description}}</p>
  </div>
`;
```

### Lifecycle Hooks
You can define an `onMount` function to execute code after the component is rendered. This is useful for initializing event listeners, fetching data, or performing other setup tasks.

```javascript
const onMount = async (props) => {
  console.log('Component mounted with props:', props);
};
```

---

## Using the Component

1. **Create the Component Builder**:
   Instantiate the `ComponentBuilder` with the component's name and code.

   ```javascript
   const exampleCompBuilder = new ComponentBuilder('example-comp', code);
   ```

2. **Add Lifecycle Hooks**:
   Optionally, add an `onMount` function.

   ```javascript
   exampleCompBuilder.addOnMount(onMount);
   ```

3. **Add Additional Props**:
   If your component requires props that are not defined in the HTML, you can add them programmatically.

   ```javascript
   exampleCompBuilder.addAdditionalProps(['logoutput']);
   ```

4. **Build the Component**:
   Call the `build` method to render the component.

   ```javascript
   exampleCompBuilder.build();
   ```

---

## Error Handling

The `ComponentBuilder` automatically validates props. If a required prop is missing or an unrecognized prop is provided, an error message will be displayed in place of the component.

Example error output:
```
Component Error
example-comp
- Property "title" is required but not provided.
- Property "unknownProp" is not recognized by the component.
```

---

## Example Components

### Navbar Component

The `navbar` component is a reusable navigation bar with dynamic links and a search feature.

```javascript
import ComponentBuilder from './component-builder.js';

const navbarCode = `
  <nav class="navbar navbar-expand-lg bg-body-tertiary fixed-top">
    <!-- Navbar HTML -->
  </nav>
`;

const onMount = async () => {
  // Initialize search functionality
};

const navbarBuilder = new ComponentBuilder('navbar', navbarCode);
navbarBuilder.addOnMount(onMount);
navbarBuilder.build();
```

Usage in HTML:
```html
<navbar></navbar>
```

---

### Example Component

A simple component that displays a title and description.

```javascript
import ComponentBuilder from './component-builder.js';

const code = `
  <div>
    <h1>{{title}}</h1>
    <p>{{description}}</p>
  </div>
`;

const onMount = async (props) => {
  console.log(props['logoutput']);
};

const exampleCompBuilder = new ComponentBuilder('example-comp', code);
exampleCompBuilder.addOnMount(onMount);
exampleCompBuilder.addAdditionalProps(['logoutput']);
exampleCompBuilder.build();
```

Usage in HTML:
```html
<example-comp
  data-logoutput="hello, world"
  data-title="Example Component"
  data-description="This is an example component."
></example-comp>
```

---

## Best Practices

1. **Use Descriptive Prop Names**: Ensure prop names are clear and meaningful.
2. **Validate Props**: Always define required props and handle missing or invalid props gracefully.
3. **Optimize `onMount`**: Keep `onMount` functions lightweight and asynchronous to avoid blocking the main thread.
4. **Reuse Components**: Create reusable components for common UI elements like navbars, cards, and modals.
5. **Test Components**: Test components with different prop values to ensure they behave as expected.

---

## Pit Falls

Make sure your property names are all lower cebab case: example-name

If you use an uppercase name, you will not be able to provide it through the attributes, because the uppercase letters get lost when retrieving the attributes from the component.
