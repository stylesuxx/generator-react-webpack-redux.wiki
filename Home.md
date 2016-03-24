Welcome to the generator-react-webpack-redux wiki!

## Routing

### react-redux-router
From your freshly created project run:

`npm install --save react-router-redux

In your root reducer import reeact-router-redux and add it to the reducers:

    import { combineReducers } from 'redux';
    import { routerReducer } from 'react-router-redux';
    const reducers = {
      routing: routerReducer
    };
    module.exports = combineReducers(reducers);
