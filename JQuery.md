## Quick Start

Load JQuery
```
<script src="https://unpkg.com/jquery@1.12.4"></script>
```

Start JQuery Code

1st Execute when the document is ready

```
$(function(){
// Document is ready
});
```

2nd…

```
$(document).ready(function(){
  $(".btn1").click(function(){
  $("p").slideToggle();
  });
});
```

Resources