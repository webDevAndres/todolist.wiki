# Welcome to the todolist wiki!

This page will explain how the code works for this project.
## The HTML
**code:**
[`<meta charset="UTF-8">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta)
[`<meta name="viewport" content="width=device-width, initial-scale=1.0">`](https://www.w3schools.com/html/html_responsive.asp)
[`<title></title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title)
[`<link rel="stylesheet" href="style.css">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link)
[`<script></script>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)
[`disabled`](https://www.w3schools.com/tags/att_input_disabled.asp)
***

 The Html for this app contains a text box for the user to enter a task. Below this is a are two buttons. There is also a textarea that will be used to display the tasks that have been entered.

## The JavaScript
**code**:
[`use strict`](https://www.w3schools.com/js/js_strict.asp)
[`Function Expression`](https://developer.mozilla.org/en-US/docs/web/JavaScript/Reference/Operators/function)
[`if else conditional statement`](https://www.w3schools.com/js/js_if_else.asp)
[`Js Best Practices`](https://www.w3schools.com/js/js_best_practices.asp)
[`JS Style guide`](https://www.w3schools.com/js/js_conventions.asp)
[`localStorage property`](https://www.w3schools.com/jsref/prop_win_localstorage.asp)
[`getItem() method`](https://www.w3schools.com/jsref/met_storage_getitem.asp)
[`return`](https://www.w3schools.com/jsref/jsref_return.asp)
[`split() method`](https://www.w3schools.com/jsref/jsref_split.asp)
[`sort() method`](https://www.w3schools.com/jsref/jsref_sort.asp)
[`session property`](https://www.w3schools.com/jsref/prop_win_sessionstorage.asp)
[`setItem()`](https://www.w3schools.com/jsref/met_storage_setitem.asp)
[`substring() method`](https://www.w3schools.com/jsref/jsref_substring.asp)
[`toUpperCase`](https://www.w3schools.com/jsref/jsref_touppercase.asp)
[`join() method`](https://www.w3schools.com/jsref/jsref_join.asp)
[`toLowerCase() method`](https://www.w3schools.com/jsref/jsref_tolowercase.asp)



***

The Javascript for this web application contains is split up into three Javascript files. Two of these files are going to be libraries that the main JS file will use.

### The library_storage.js file contains the JS code for working with items in local storage. 

This file starts with the getStorage function expression that accepts a "key" parameter and returns an array. The "key" parameter is used to retrieve the associated item from local storage which will be stored in a variable called storage. Then this function will check the storage variable for an empty string, if it contains an empty string, the function will return an empty array. Otherwise, there are elements in the storage variable and the `split() method` of the string object and the pipe separator are used to create an array and then return that array as the value of the function.

The setStorage function accepts two parameters, a key and an array. The function first checks the array parameter by using the `isArray() method` of the array object to make sure that the second parameter is an array. If it is not this function does nothing. If it is an array, the function uses the `join() method` of the array object and the pipe separator to create a string. Then the `setItem() method` of the localStorage object to add the string to local storage by using the key parameter and the storageString variable.

The clearStorage function accepts one parameter, a key parameter that will be used to identify which item in localStorage to clear. This function uses the `setItem() method` to set the value of the key parameter to an empty string.

### The library_tasklist file contains the JS for working the task list.

The sortTaskList function accepts one parameter, an array of tasks. This function starts off by using the `isArray() method` of the array object to make sure that the tasks parameter is an array. If it is an array then the `sort() method` of the array is used to sort the tasks. Last, this function returns the boolean value of the isArray method call.

The displaySortedTaskList function accepts three parameters, an array, a div, and an event handler. This function will be used to sort the tasks and display them in the tasks div. This function starts by declaring a variable called html and setting the value to an empty string. Then the tasks array is passed to the sortTaskList function which will sort the tasks and return a value of true or false that will be stored in the isArray variable. Next, if isArray is true then the function loops through the tasks argument and constructs an HTML string that puts each task in the array in a p element with an a element inside it. To make sure each task is displayed correctly the id is given the value of the index of the task item in the array. After the html string is completed this function uses the innerHTML property of the element in the div parameter to display the tasks in the browser. After the tasks are created this function adds event handlers to each of the tasks by using the div's `getElementsByTagName() method` to get all the <a> tags in the div. Then it loops through each link assigning the function in the handler parameter of this function as the link's click event handler.

The deleteTask function accepts an array and an index parameter. This function starts by passing the tasks array to the sortTaskList function to sort the tasks and return a true and false value. If the isArray is true then the `splice() method` of the array is used to remove the task item from the array.

The capitalizeTask function accepts a string parameter. The function begins by using the `substring() method` of the string parameter to remove the first letter and store that in a variable called first. Then the `toUpperCase() method` is applied to the first variable to capitalize the letter followed by the remaining characters to create a new string that will be returned.

### The task_list file is the main JavaScript file for the application.

This file begins with the $ function that was created to select an element. Then a global tasks variable is created and initialized with an empty array.

The displayTaskList function is used to display the task list on the page. The first thing this function does is check if there are elements in the global tasks array, if there isn't any then it retrieves the tasks that are in storage. Then it passes three arguments to the displaySortedTaskList function of the tasklist library to load the tasks. The three arguments are going to be the array of tasks, followed by the div element that will be used to display the tasks and the deleteFromTaskList function that will be attached to the delete links. Lastly, the focus is going back to the task text box.

The addToTaskList function adds the task entered by the user to the global tasks array and to local storage. First, the function gets the text box element and checks it to make sure the user entered a task. If the user has entered a task, then the function calls the push method to add the capitalized task to the tasks array. After that is done, the setStorage function is called from the storage library, and a key value and the tasks array is passed the the function. Next, the text box is cleared and the list is updated by calling the displayTaskList function.

The deleteFromTaskList function deletes a task from local storage. The first thing this function does is pass the tasks array, and the id of the clicked link to the deleteTask function. Then it calls the setStorage function to save the update task list and calls the displayTaskList function to display the updated task list.

The clearTaskList function clears the global tasks array and local storage. It starts by setting the length of the tasks array to 0, then passes the key value to the clearStorage function. Finally, the tasks text box is set to an empty string and the focus is set back to the task text box.

At the bottom of the file, the window.onload function attaches the event handlers to the events.