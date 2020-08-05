# This page contains the changes to the application


## The JavaScript
**code**:
[`localStorage property`](https://www.w3schools.com/jsref/prop_win_localstorage.asp)
[`getItem() method`](https://www.w3schools.com/jsref/met_storage_getitem.asp)
[`return`](https://www.w3schools.com/jsref/jsref_return.asp)




***

### The library_tasklist file contains the JS for working the task list.

The displaySortedTaskList function accepts three parameters, an array, a div, and an event handler. This function will be used to sort the tasks and display them in the tasks div. This function starts by declaring a variable called html and setting the value to an empty string. Then the tasks array is passed to the sortTaskList function which will sort the tasks and return a value of true or false that will be stored in the isArray variable. Next, if isArray is true then the function loops through the tasks argument and constructs an HTML string that puts each task in the array in a p element with an a element inside it. To make sure each task is displayed correctly the id is given the value of the index of the task item in the array. After the html string is completed this function uses the innerHTML property of the element in the div parameter to display the tasks in the browser. After the tasks are created this function adds event handlers to each of the tasks by using the div's `getElementsByTagName() method` to get all the <a> tags in the div. Then it loops through each link assigning the function in the handler parameter of this function as the link's click event handler.

The deleteTask function accepts an array and an index parameter. This function starts by passing the tasks array to the sortTaskList function to sort the tasks and return a true and false value. If the isArray is true then the `splice() method` of the array is used to remove the task item from the array.


### The task_list file is the main JavaScript file for the application.

This file begins with the $ function that was created to select an element. Then a global tasks variable is created and initialized with an empty array.

The displayTaskList function is used to display the task list on the page. The first thing this function does is check if there are elements in the global tasks array, if there isn't any then it retrieves the tasks that are in storage. Then it passes three arguments to the displaySortedTaskList function of the tasklist library to load the tasks. The three arguments are going to be the array of tasks, followed by the div element that will be used to display the tasks and the deleteFromTaskList function that will be attached to the delete links. Lastly, the focus is going back to the task text box.

The addToTaskList function adds the task entered by the user to the global tasks array and to local storage. First, the function gets the text box element and checks it to make sure the user entered a task. If the user has entered a task, then the function calls the push method to add the capitalized task to the tasks array. After that is done, the setStorage function is called from the storage library, and a key value and the tasks array is passed the the function. Next, the text box is cleared and the list is updated by calling the displayTaskList function.

The deleteFromTaskList function deletes a task from local storage. The first thing this function does is pass the tasks array, and the id of the clicked link to the deleteTask function. Then it calls the setStorage function to save the update task list and calls the displayTaskList function to display the updated task list.

The clearTaskList function clears the global tasks array and local storage. It starts by setting the length of the tasks array to 0, then passes the key value to the clearStorage function. Finally, the tasks text box is set to an empty string and the focus is set back to the task text box.

At the bottom of the file, the window.onload function attaches the event handlers to the events.