# Templating engine
In JavaScript is het mogelijk om templates te maken om zo sneller een HTML pagina te kunnen maken, zonder voor elke pagina een gedeelte van de code te hoeven kopiëren. Je kunt dit met verschillende templating engines doen waaronder: EJS, handlebars, Mustache, doT en nog vele andere.

Laten we deze vier wat beter onder de loep nemen.
## EJS 

### Gebruik
```
let ejs = require('ejs');
let people = ['geddy', 'neil', 'alex'];
let html = ejs.render('<%= people.join(", "); %>', {people: people});
```
```
<ul>
  <% users.forEach(function(user){ %>
    <%- include('user/show', {user: user}); %>
  <% }); %>
</ul>
```

## Handlebars

### Gebruik
```
const Handlebars = require("handlebars");
```
```
<script id="entry-template" type="text/x-handlebars-template">
  <div class="entry">
    <h1>{{title}}</h1>
    <div class="body">
      {{body}}
    </div>
  </div>
</script>
```

## Mustache 

### Gebruik

```
var Mustache = require('mustache');

var view = {
  title: "Joe",
  calc: function () {
    return 2 + 4;
  }
};

var output = Mustache.render("{{title}} spends {{calc}}", view);
```

```
// file: render.js

function renderHello() {
  var template = document.getElementById('template').innerHTML;
  var rendered = Mustache.render(template, { name: 'Luke' });
  document.getElementById('target').innerHTML = rendered;
}
```

```
<html>
  <body onload="renderHello()">
    <div id="target">Loading...</div>
    <script id="template" type="x-tmpl-mustache">
      Hello {{ name }}!
    </script>

    <script src="https://unpkg.com/mustache@latest"></script>
    <script src="render.js"></script>
  </body>
</html>
```

## doT

### Gebruik

```
var dots = require("dot").process({path: "./views"});
// using .jst files
var render = require('./views/mytemplate');
render({foo:"hello world"});
// using .dot files
dots.mydottemplate({it: "dot"});
```

## Conclusie
Na aanbevelingen van de docent heb ik ervoor gekozen om handlebars te gebruiken. Handlebars komt na de verschillende templating engines te hebben vergeleken ook als een overzichtelijke methode over. 
