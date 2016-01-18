The following examples are performed using the Redux implementation of Flux.

Ideally you will have a reducer for each entity in your application. Your app will get a structure similar to this:

```
/
|- reducers
| |- entities
| | |- index.js
| | |- books.js
| | |- animals.js
| | |- characters.js
```

`index.js` uses the `combineReducers` function from redux.

### Example reducer

The following example converts the plain JavaScript object to a custom class, it also integrates with Immutable objects.

```js
// reducers/entities/characters.js
import { toMap } from 'uncover';
import Immutable from 'immutable';
import Character from './Character';

// in this example we use the immutable library instead of plain JavaScript
// objects
export default function (state = Immutable.Map(), action) {
  var map = toMap(action.entities, 'characters',
    // add a custom mapping function. This argument is optional. If this 
    // function returns an object then this object will override the current 
    // map
    (map, item) => map.set(item.id, new Character(item)),
    // supply an object to use as map, default is {}
    Immutable.Map()
  );
  if (map) return state.merge(map);
  // now continue the default actions
  switch (action.type) {
    default:
      return state;
  }
}
```

### Creating initial data

The step to create consistent initial data with { key -> value } maps and parsed objects is very small when using this library in its ideal structure.

Let's assume you send the initial data to the client as as a global `__initialState` variable. This variable might look like this:

```js
{
  entities: {
    books: [
      {
        title: 'Bible',
        id: 1,
        characters: [
          {
            id: 4,
            name: 'Mozes',
            bookId : 1
          }, {
            id: 5,
            name: 'Abraham',
            bookId : 1
          }
        ]
      }
    ]
  }
}
```

This variable might be nested and the objects are per definition not yet parsed to model classes. We can fix this by running this code before creating the redux store:

```js
import entityReducer from './reducers/entities';

function getInitialData () {
  var data = window.__initialState || {};
  var { entities } = data;
  if (entities) {
    data.entities = entityReducer(undefined, {
      entities: uncover(data.entities)
    });
  }
  return data;
}
```
