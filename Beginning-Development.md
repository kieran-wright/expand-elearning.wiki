# Expand E-learning Framework

## Local Web Server
During development Expand has an easy way to test your course content without having to upload it to a server or a LMS after every content change. Simply run:

`$ npm run expand-server`

Now just visit <a href="http://localhost:8000/course/index.html" target="_blank">http://localhost:8000/course/index.html</a> in a web browser to test your course content as you develop.
<a href="https://www.npmjs.com/package/local-web-server" target="_blank">Click here</a> to see config options for the web server.

Once you have started the web server you will need to open a new Command Line window and cd to the location of your course and then into node_modules/expand-elearning. E.g. if Expand was installed on the Desktop you would run:

`$ cd Desktop/node_modules/expand-elearning`

Now you have two Command Line windows open. One running your local web server and the other ready for you to publish your SCORM e-learning course, which we will cover shortly.

## Expand Structure
Once you've installed Expand you'll see an example e-learning course within the **course** folder. This is made up from a combination of HTML, CSS and JS files. Below are some details about how Expand works:

* Within index.html, Expand loads the following; header.html, footer.html, loader.html, return.html and page1.html.
* Each time the user goes to another page page1.html is replaced with the next page, page2.html. This means that the browser doesn't reload upon every page load.
* The only files which you will need to edit and create are the content of page1.html, page2.html etc. If you wish to customise the other files such as header.html, you can but it isn't necessary.

### Important
In order for Expand to handle bookmarking and page navigation it is important that you follow the file naming convention when creating your course content. The naming convention for the content pages simply follows page1.html, page2.html, page3.html etc.
Within the example course when you first downloaded Expand you will see that there are four content pages from page1.html to page4.html. To add more pages of content simply duplicate one of these content pages and rename it page5.html. Expand will handle navigation from page4.html to page5.html without you needing to do anything else. You just need to update the lastPage configuration within expand.js so that it equals the same number as your last page of content. For example, if your last page is page7.html, set lastPage to equal 7 within expand.js. The first step before publishing which the documentation details on the Publishing page covers this.

***
[< Back](https://github.com/kieran-wright/expand-elearning/wiki/Installation)
 | [Next >](https://github.com/kieran-wright/expand-elearning/wiki/Expand-Functions)