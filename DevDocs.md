# DevDocs

## Components

### About

We use a custom made component system, made by [Julian Mostbauer](https://github.com/Julian-Mostbauer)

The components work are used to minimize duplicate code, which is a big part of our code.

### Usage

```js
<script
    type="module"
    src="components/{component-name}.js"
    id="{component-name}-component"
    data-example="example data"
></script>
```

Place the script block where the element is supposed to appear when loaded. The script always has to be of type **module**.
The src is the js file containing the component. The id follows the scheme of "{component-name}-component" without this,
the component can not be placed. Props can be given to the component by given attributes that start with "data-". If a required prop is missing, the component will not be build. If additional unused props are found, they will be ignored.

### Example

Component: [Navbar](https://github.com/Julian-Mostbauer/LinuxRicingGuide/wiki/Navbar%E2%80%90Component)
```js
<script
    type="module"
    src="components/navbar.js"
    id="navbar-component"
></script>
```