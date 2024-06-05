### Redux Thunk:

With Redux Thunk, we write action creators that return a function (thunk) instead of a plain action. This function receives dispatch and getState as arguments, allowing it to perform asynchronous operations and dispatch actions at any point.