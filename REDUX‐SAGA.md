Link : https://www.javatpoint.com/what-is-redux-saga


Middlewares are used to handle api calls and async calls in a smoother way.

Saga comes in between Action and reducer.

 ### React Saga: 
 Redux-Saga is to organize and manage the side effects (i.e. asynchronous things like data fetching and impure things like accessing the browser cache) easier to manage, more efficient to execute, easy to test, and better at handling failures.

### Creating Asynchronous calls
Redux Saga uses the ES6 generator function for asynchronous calls. These generators allow the synchronously written code to be converted into asynchronous calls. Also, at each asynchronous call, the generator pauses the calls until the previous call is completed.

**call, put, takeEvery** are Redux Saga effects used to handle side effects in Redux.

**yield**: This is a keyword used in generator functions to pause the function's execution and return a value. In Redux Saga, yield is used to make the generator function wait for asynchronous actions to complete.

**call**: This is an effect provided by Redux Saga to call a function. It takes a function and its arguments, then returns a descriptor to be interpreted by the middleware. It's used to handle asynchronous calls, like API requests.

**put**: This effect is used to dispatch an action to the Redux store. It's similar to dispatch in Redux.

**takeEvery**: This is a Redux Saga helper function that watches for dispatched actions and runs the provided saga each time the action is dispatched.

 **StrictEffect**:  is a type in Redux-Saga that enforces stricter typing on the effects yielded by sagas, promoting type safety and reducing potential runtime errors.


 Redux reducers must be pure functions (they should only derive the new state from the previous state and the action, without causing side effects), handling side effects directly in reducers is not recommended. Instead, side effects are managed in middleware. Redux Saga is one such middleware designed to handle complex side effects efficiently.

**generator functions**:  in Redux Saga provides a powerful way to manage asynchronous workflows declaratively, making the code more readable, testable, and maintainable. The ability to pause and resume execution, handle errors gracefully, and manage complex async logic makes generator functions a perfect fit for handling side effects in Redux.


**summary:**

* **yield** pauses and resumes generator functions.

* **call** makes asynchronous function calls, often to APIs.

* **put** dispatches actions to the Redux store.

* **takeEvery** listens for specified actions and triggers corresponding saga functions.


1. Why call() instead of axios/fetch?
* 1.  handling errors
* 2. control flow
* 3. Dependency injection
* 4. consistency

* **Control Flow and Concurrency**

**Redux Thunk:** Control flow is managed manually within the thunk function. Concurrency handling, such as debouncing, throttling, or cancellation, requires additional manual implementation.

**Redux-Saga:** Control flow is more sophisticated and built into the library. Sagas can easily manage complex patterns like race conditions, sequencing, and parallel execution using effects like takeEvery, takeLatest, race, and all.

* **Declarative vs. Imperative**

Redux Thunk: Thunks use an imperative style, directly executing logic inside action creators. This can make the code harder to read and maintain as complexity grows.

Redux-Saga: Sagas use a declarative style, yielding effects that describe what should happen. The middleware takes care of executing these effects, resulting in cleaner and more maintainable code.

* **Error Handling**

Redux Thunk: Error handling is done within the async function, typically using try/catch blocks.

Redux-Saga: Error handling is also done within generator functions using try/catch blocks, but sagas provide more powerful tools for managing errors across complex asynchronous workflows.

* **Testing**

Redux Thunk: Testing requires mocking dispatch and state. It can be less straightforward as the function directly performs async operations.

Redux-Saga: Testing is simpler and more robust due to the declarative nature of effects. You can easily mock the yielded effects and assert the expected behavior without executing the side effects.
