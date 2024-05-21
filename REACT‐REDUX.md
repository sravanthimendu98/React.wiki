React Redux  : 
React is a open-source js library, it uses redux to build user-interfaces.
Redux allows the react component to read data from store and dispatch through actions into store to update the data.

STORE: A Store is a place where the entire state of your application lists. It manages the status of the application and has a dispatch(action) function.

ACTION: Action is sent or dispatched from the view which are payloads that can be read by Reducers. It is a pure object created to store the information of the user's event. It includes information such as type of action, time of occurrence, location of occurrence, its coordinates, and which state it aims to change.

REDUCER: Reducer read the payloads from the actions and then updates the store via the state accordingly. It is a pure function to return a new state from the initial state.

