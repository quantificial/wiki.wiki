## CSS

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




## Resources
