# DevDocs

## Navbar

### About

The navbar is stored in a js file, that can be used in any html file for consistency and easier modifications.

### Usage

`<script src="navbar-loader.js" id="navbar-wrapper"></script>`

### Effect

The script will replace the script element with the navbar element. This means the script should be placed where the navbar should appear when its loaded.

### Example:

```html
...    
</head>
    <body data-bs-theme="dark">
        <script src="navbar-loader.js" id="navbar-wrapper"></script>
        <div ...
```