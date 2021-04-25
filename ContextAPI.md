ContextAPI
---
we use Context when we want to pass data to whole app (different parent, level)
in this example we will use it to pass `isLoggedIn` to Navigation bar to determine whether User has been logged in.

first we created the AuthContext and define data (isLoggedIn) and the value that set in this context is not initialize value it just provide IDE to easily show recommend property for you
```javascript
import React from 'react'

const AuthContext = React.createContext({
    isLoggedIn: false
})

export default AuthContext
```
Next import AuthContext on the most top component that you want to pass data around (in this case in App.js which is the root of our app)
use it with `AuthContext.Provider` and pass value props (this is the value where it use)
```javascript
import AuthContext from './store/auth-context'

function App() {
  const [isLoggedIn, setIsLoggedIn] = useState(false);

  ...

  return (
    <AuthContext.Provider value={{ isLoggedIn: isLoggedIn }}>
      <MainHeader isAuthenticated={isLoggedIn} onLogout={logoutHandler} />
      <main>
        {!isLoggedIn && <Login onLogin={loginHandler} />}
        {isLoggedIn && <Home onLogout={logoutHandler} />}
      </main>
    </AuthContext.Provider>

  );
}

...

```
Now go to Component where we want to use our Context
and Add `AuthContext.Consumer` and wrap your previous component with function that receive 'ctx'
```javascript
import React from 'react';
import AuthContext from '../../store/auth-context'; // <--- don't forget to import this !

import classes from './Navigation.module.css';

const Navigation = (props) => {
  return (
    <AuthContext.Consumer>
      {(ctx) => ( // <--- wrap your previous component with this function that has 'ctx' as a input argument.
        <nav className={classes.nav}>
          <ul>
            {ctx.isLoggedIn && ( // <--- Now you use ctx value 👍 
              <li>
                <a href="/">Users</a>
              </li>
            )}
            {ctx.isLoggedIn && (
              <li>
                <a href="/">Admin</a>
              </li>
            )}
            {ctx.isLoggedIn && (
              <li>
                <button onClick={props.onLogout}>Logout</button>
              </li>
            )}
          </ul>
        </nav>
      )}
    </AuthContext.Consumer>
  );
};
```
Also you can use `useContext` instead of wrapping your component with `SomeContext.Consumer` like the following.
Now its look more cleaner..
```javascript
import React, { useContext } from 'react';
import AuthContext from '../../store/auth-context';

import classes from './Navigation.module.css';

const Navigation = (props) => {
  const ctx = useContext(AuthContext) // <--- useContext here and pass AuthContext to it.

  return (
        <nav className={classes.nav}>
          <ul>
            {ctx.isLoggedIn && (
              <li>
                <a href="/">Users</a>
              </li>
            )}
            {ctx.isLoggedIn && (
              <li>
                <a href="/">Admin</a>
              </li>
            )}
            {ctx.isLoggedIn && (
              <li>
                <button onClick={ctx.onLogout}>Logout</button>
              </li>
            )}
          </ul>
        </nav>
  );
};

export default Navigation;

```
more example on passing onLogout in Context [link](https://github.com/sovernut/react-side-effect/commit/495d4da15e115348f2b6671d1f0a3b0d5c4731ea)

### Custom Component for Context Provider
now we are creating custom component for context provider and cover the app with that context 
so we can use this instead of `AuthContext.Provider` and every child components can use context via `useContext` as wrote above.
```javascript
import React, { useState,useEffect } from 'react'

const AuthContext = React.createContext({
    isLoggedIn: false,
    onLogout: () => { },
    onLogin: () => { }
})

export const AuthContextProvider = (props) => { // <--- create new Component called `AuthContextProvider`
    const [isLoggedIn, setIsLoggedIn] = useState(false) // <--- all login state is set in this component 😮 
    const isLoggedInData = "isLoggedIn"

    useEffect(() => {
        const loginInfo = localStorage.getItem(isLoggedInData)
        if (loginInfo === "1") setIsLoggedIn(true)
      }, [])

    const logoutHandler = () => {
        setIsLoggedIn(false)
        localStorage.removeItem(isLoggedInData)

    }
    const loginHandler = () => {
        setIsLoggedIn(true)
        localStorage.setItem(isLoggedInData, "1")

    }
    return <AuthContext.Provider value={{
        isLoggedIn: isLoggedIn,
        onLogout: logoutHandler,
        onLogin: loginHandler,
    }}>{props.children}</AuthContext.Provider>
}


// -------------- INDEX.JS --------------
import './index.css';
import App from './App';
import { AuthContextProvider } from './store/auth-context';

ReactDOM.render(<AuthContextProvider><App /></AuthContextProvider>, document.getElementById('root'));

// -------------- Every other child component --------------
 
...
// Example 👍 
const { isValid: emailIsValid } = emailState;
  const { isValid: passwordIsValid } = passwordState;
  const authContext = useContext(AuthContext)

  const submitHandler = (event) => {
    event.preventDefault();
    authContext.onLogin(emailState.value, passwordState.value);
  };

...
```

### Note about Context
- its not suitable for frequency change data