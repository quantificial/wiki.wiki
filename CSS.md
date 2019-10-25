### standard

apply border-box
```css
    :root {
      box-sizing: border-box;
    }

    *,
    ::before,
    ::after {
      box-sizing: inherit;
    }
```

### float sample
https://raw.githubusercontent.com/quantificial/css-in-depth/master/ch04/listing-4.18.html


clear fix for container with float elements
```css
    .clearfix::before,
    .clearfix::after {
      display: table;
      content: " ";
    }
    .clearfix::after {
      clear: both;
    }
```

clear fix for odd element
```css
    .media {
      float: left;
      width: 50%;
      padding: 1.5em;
      background-color: #eee;
      border-radius: 0.5em;
    }

    .media:nth-child(odd) {
      clear: left;
    }
```

apply row break to float items
```css
    .row {
      margin-left: -0.75em;
      margin-right: -0.75em;
    }

    .row::after {
      content: " ";
      display: block;
      clear: both;
    }
```

### flex box

flex container, such as nav bar
```css
    .site-nav {
      display: flex;
      padding: .5em;
      background-color: #5f4b44;
      list-style-type: none;
      border-radius: .2em;
    }
```

another flex container sample
```css
    .flex > * + * {
      margin-top: 0;
      margin-left: 1.5em;
    }
```



## Resources
