# DevDocs

## Components

### About

We use a custom made component system, made by [Julian Mostbauer](https://github.com/Julian-Mostbauer)

The components work are used to minimize duplicate code, which is a big part of our code.

### Usage

The component script element is placed where the component will end up. It can be supplied with props in the attributes, depending on which component is being used. The component always has to marked with the "data-component" attribute. This tells it which component it is. 

Components need to be loaded once per document. This can happen in two ways:

1. In the component itself:

This can be used when there is only one of that type of component, like in the navbar. This saved a bit of code. Example:

```js
        <script
            type="module"
            src="components/navbar.js"
            data-component="navbar"
        ></script>
```

2. In the header:

When there are multiple components of the same type, you can use one singular script element to load all of them. 
This is better for most components. Example:

```js
<head>
...
<script type="module" src="components/card.js"></script>
...
</head>
<body>
...
<script
    data-component="card"
    data-image-path="../assets/img/card-main-page.png"
    data-title="Test"
    data-description="test"
    data-link="test"
></script>
...
</body>
```

### Props

Supplied in attributes. Prefixed with "data-". Unnecessary props or missing ones will cause the component to not render, but an error component instead. The error component informs you about what went wrong.