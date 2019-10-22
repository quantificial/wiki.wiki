## CSS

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


## Resources
