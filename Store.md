We use a centralised store for the app with [Redux](https://redux.js.org/). You can find here all informations about how we use is into the application.

# Context

The store is located at [src/store](https://github.com/coach-marketplace/app/tree/staging/src/store) and is split into different modules base on domains.  
  
We are using [Redux-thunk](https://github.com/reduxjs/redux-thunk) to handle asynchronous functions into actions.  

## Folder structure

```
|-store
  |--index
  |--modules
    |--state
    |--selectors
    |--actions
    |--reducers
    |--constants
```

### State

The state is the representation of the data structure. Will define how the data is stored in the global redux state.

### Selectors

Selectors are function return you specific data from the store.

### Actions

Actions are asynchronous functions you want to execute to change the global state

### Reducers

Reducers will mutate synchronously the state, it's also here that the logic is, based on the received data.

### Constants

Constant represent each actions from the store. They are use in actions and reducers.

## Store structure

```js
state = {
  domainName: {
    ...data,
    actions: {
      actionName: {
        status: "" || "loading" || "failed" || "success",
        error: null || "Error message"
      }
    }
  }
}
```

The store structure always follow the same schema. All domains (user, sport, exercise, workouts,...) are stored as an object by their name (e.g. `program` which represent a sport program). Then you find inside all related data you need (e.g. `current`, `list`,...). For all domains, their is an `actions` key will contain all sub-keys for each actions (e.g. `fetchAll`, `update`,...), theses keys will help to store the status of each actions and the error message if any error occurred.