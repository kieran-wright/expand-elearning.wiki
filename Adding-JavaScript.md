# Expand E-learning Framework
## Adding JavaScript
There are a couple of ways which you can add JavaScript to your e-learning course. The way you do it is up to you as a developer.

###1
Just like the Expand example e-learning course on page2.html you can add script tags to each page of content. The benefit of this is that when another developer amends the course, all JavaScript relating to that page will be within the relevant html page of content. The disadvantage is that you cannot reuse JavaScript functions across your different pages of content. For example:

```
<script type="text/javascript">
function hello() {
  console.log("hello world");
}
</script>
```

###2
Add a custom JavaScript file which holds all JavaScript for your pages of content. Simply add a new script link at the bottom of index.html. For example add the following to the bottom of index.html:

`<script src="js/custom.js"></script>`

***
[< Back](https://github.com/kieran-wright/expand-elearning/wiki/Adding-JavaScript)
 | [Next >](https://github.com/kieran-wright/expand-elearning/wiki/Changing-Header,-Footer-and-Loader)