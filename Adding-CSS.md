# Expand E-learning Framework

## Adding CSS
There is a couple of ways which you can add CSS to your e-learning course. The way you do it is up to you as a developer.

###1
Just like the Expand example e-learning course on page2.html you can add style tags to each page of content. The benefit of this is that when another developer amends the course, all style relating to that page will be within the relevant html page of content. The disadvantage is that you cannot reuse styles across your different pages of content. For example:

```
<style type="text/css">
h1{
  color: blue;
}
</style>
```

###2
Add a custom CSS file which holds all style for your pages of content. Simply add a new stylesheet link within index.html. For example add the following to the head of index.html:

`<link href="css/custom.css" rel="stylesheet">`

***
[< Back](https://github.com/kieran-wright/expand-elearning/wiki/Expand-Functions)
 | [Next >](https://github.com/kieran-wright/expand-elearning/wiki/Adding-JavaScript)