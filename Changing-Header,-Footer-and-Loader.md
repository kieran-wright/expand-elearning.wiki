# Expand E-learning Framework
## Changing Header or Footer
To change the content of the header or footer simply open header.html or footer.html and make the changes you wish within the div.

## Changing the Loader
To change the loader, open loader.html and make changes within the div. Also change the CSS within style.css if required within the Loader section.

## Removing Header or Footer
To delete either the header or footer, delete the header.html or footer.html file. Within index.html remove the corresponding div with the appropriate id of either header or footer. Within the expand.js file there is a function named `loadContent()`, delete the corresponding line of code to stop Expand from loading either the header or footer. **Remember** when removing the footer to add navigation in another way to allow users to navigate through your e-learning course and to allow Expand to save progress to the LMS which is what the `expand_next();` and `expand_back();` functions handle within footer.html.

## Removing Loader
To remove the loader, delete the loader.html file. Within index.html remove the loader div. Delete the CSS from the style.css file within the Loader section. Finally, within the expand.js file there is a function named `loadContent()`, delete the corresponding line of code to stop Expand from loading the loader.

***
[< Back](https://github.com/kieran-wright/expand-elearning/wiki/Changing-Header,-Footer-and-Loader)
 | [Next >](https://github.com/kieran-wright/expand-elearning/wiki/Publishing)