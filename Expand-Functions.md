# Expand E-learning Framework

## Expand Functions
As you will see within the Expand example e-learning course, Expand includes a variety of functions which you can use when developing your e-learning course. See some of the examples within the code of the example e-learning course. Here is a full list of functions:

* `expand_next();` - Navigates to the next page. To navigate to a page other than the next one simply pass the page number which you wish to navigate to. E.g. to skip to page 3 simply use `expand_next(3);`.
* `expand_back();` - Navigates to the previous page. Just like skipping pages forwards, you can also skip back. E.g. to skip back to page 1 use `expand_back(1);`.
* `expand_showLoader();` - Shows the loader.
* `expand_hideLoader();` - Hides the loader.
* `expand_setItem();` - Allows you to save data to the LMS. This is passed into an array in key and value pairs. Pass in the name of the key along with the value you wish to save. E.g. if 'q1' was a variable you wanted to save use `expand_setItem('question1', q1);`.
* `expand_getItem();` - Retrieves data from the LMS. Simply pass the name of the key which you saved using setItem. E.g. to get 'q1' back use `expand_getItem('question1');`.
* `expand_complete();` - Sets the completion status of the course. Pass in either 'completed', 'incomplete', 'passed' or 'failed'. E.g. to set the completion status as completed use `expand_complete('completed');`.
* `$ npm run expand-server` - Run within Command Line, this creates a local web server located at http://localhost:8000.
* `$ npm run expand-scorm` - Run within Command Line, this publishes a SCORM conformant zip.


***
[< Back](https://github.com/kieran-wright/expand-elearning/wiki/Beginning-Development)
 | [Next >](https://github.com/kieran-wright/expand-elearning/wiki/Adding-CSS)