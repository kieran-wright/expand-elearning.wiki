# Expand E-learning Framework
## Publishing
To publish to a SCORM zip there are just a couple of steps.
### 1
Within course/js/expand.js at the top set the variable of lastPage equal to the total page numbers within your course. E.g. if you have up to page8.html of content, simply set lastPage equal to 8.

### 2
Within gulpfile.js enter the information about your course such as the name of the course. This will be used within the SCORM information once published. There are three values to change:
* courseId
* SCOtitle
* moduleTitle

### 3 
Now simply run the following code within Command Line once you are within the node_modules/expand-elearning directory.

`$ npm run expand-scorm`

***

You will now have a new folder named **scorm** within expand-elearning directory with a SCORM zip file. Simply upload this to your LMS and you have a fully SCORM conformant e-learning course built using Expand.

***
[< Back](https://github.com/kieran-wright/expand-elearning/wiki/Changing-Header,-Footer-and-Loader)