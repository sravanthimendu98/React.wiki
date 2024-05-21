**Link**: https://www.freecodecamp.org/news/react-18-new-features/

### React 18 New Features 
* Concurrent Features
* Transitions 
* Automatic Batching          
* Suspense on the server

###  Automatic Batching:

In React, batching helps to reduce the number of re-renders that happen when a state changes, when you call setState. Previously, React batched state updates in event handlers

![image](https://github.com/sravanthimendu14/React-Vite/assets/155073505/1e75b6c3-83fc-4bd2-9e35-d6fbd1b9f336)

However, state updates that happened outside of event handlers were not batched. For example, if you had a promise or were making a network call, the state updates would not be batched. 

![image](https://github.com/sravanthimendu14/React-Vite/assets/155073505/84fc1643-20a9-4a7d-9a4c-3fd985dbb732)


**Concurrency:**

In React 18 with concurrent rendering, React can interrupt, pause, resume, or abandon a render. This allows React to respond to the user interaction quickly even if it is in the middle of a heavy rendering task.

Before React 18, rendering was a single, uninterrupted, synchronous transaction and once rendering started, it couldn’t be interrupted.

Concurrency is a foundational update to React’s rendering mechanism. Concurrency allows React to interrupt rendering.

**Transitions:**

Transitions can be used to mark UI updates that do not need urgent resources for updating.
You can mark updates as non-urgent by using **startTransition**

These non-urgent updates are called transitions. By marking non-urgent UI updates as "transitions", React will know which updates to **prioritize**. This makes it easier to optimize rendering and get rid of stale rendering.

![image](https://github.com/sravanthimendu14/React-Vite/assets/155073505/d7f31a4e-db8e-4531-811d-35fe9e972ebd)


**Suspense on the server**:

Suspense is a React feature that allows developers to display a temporary or "fallback" UI while waiting for data to load. Once the data is loaded the component that needed the data is rendered.

The Suspense component receives two props, children and fallback. It then renders fallback until all the data required by children is available and children can be rendered.

**Suspense can be used in the following scenarios:**

Displaying a fallback while content is loading
Revealing nested content as it loads
Showing stale content while fresh content is loading
Indicating that a transition is happening


**A Suspense component can only be activated by one of the following triggers:**

1. Data fetching with Suspense-enabled frameworks like Next.js and Remix
2. Lazy loading with React.lazy


