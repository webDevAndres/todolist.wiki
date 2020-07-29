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
[`reverse() method`](https://www.w3schools.com/jsref/jsref_reverse.asp)
[`map() method`](https://www.w3schools.com/jsref/jsref_map.asp)
[`session property`](https://www.w3schools.com/jsref/prop_win_sessionstorage.asp)
[`setItem()`](https://www.w3schools.com/jsref/met_storage_setitem.asp)
[`substring() method`](https://www.w3schools.com/jsref/jsref_substring.asp)
[`toUpperCase`](https://www.w3schools.com/jsref/jsref_touppercase.asp)
[`logical NOT (!)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_NOT)
[`splice() method`](https://www.w3schools.com/jsref/jsref_splice.asp)
[`join() method`](https://www.w3schools.com/jsref/jsref_join.asp)
[`filter() method`](https://www.w3schools.com/jsref/jsref_filter.asp)
[`toLowerCase() method`](https://www.w3schools.com/jsref/jsref_tolowercase.asp)
[`indexOf() method`](https://www.w3schools.com/jsref/jsref_indexof.asp)



***

The Javascript for this web application contains is split up into three Javascript files. Two of these files are going to be libraries that the main JS file will use.

### The library_storage.js file contains the JS code for working with items in local storage. 

This file starts with the getStorage function expression that accepts a "key" parameter and returns an array. The "key" parameter is used to retrieve the associated item from local storage which will be stored in a variable called storage. Then this function will check the storage variable for an empty string, if it contains an empty string, the function will return an empty array. Otherwise, there are elements in the storage variable and the `split() method` of the string object and the pipe separator are used to create an array and then return that array as the value of the function.

The setStorage function accepts two parameters, a key and an array. The function first checks the array parameter by using the `isArray() method` of the array object to make sure that the second parameter is an array. If it is not this function does nothing. If it is an array, the function uses the `join() method` of the array object and the pipe separator to create a string. Then the `setItem() method` of the localStorage object to add the string to local storage by using the key parameter and the storageString variable.

The clearStorage function accepts one parameter, a key parameter that will be used to identify which item in localStorage to clear. This function uses the `setItem() method` to set the value of the key parameter to an empty string.

### The library_tasklist file contains the JS for working the task list.

The sortTaskList function accepts a one parameter, an array of tasks. This function starts off by using the `isArray() method` of the array object to make sure that the tasks parameter is an array. If it is an array then the `sort() method` of the array to sort the tasks. Last, this function returns the boolean value of the isArray method call.

At the bottom of the file, the window.onload function attaches the event handlers to the events.