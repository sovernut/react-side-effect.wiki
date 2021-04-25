### Note about useEffect when learning course React in Udemy (Maximilian Schwarzmüller)

```javascript
import React, { useState,useEffect } from 'react';

import Login from './components/Login/Login';
import Home from './components/Home/Home';
import MainHeader from './components/MainHeader/MainHeader';

function App() {
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  const isLoggedInData = "isLoggedIn"

  useEffect(() => {
    const loginInfo = localStorage.getItem(isLoggedInData)
    if (loginInfo === "1") setIsLoggedIn(true)
  },[])

  const loginHandler = (email, password) => {
    // We should of course check email and password
    // But it's just a dummy/ demo anyways
    setIsLoggedIn(true);
    localStorage.setItem(isLoggedInData, "1")
  };

  const logoutHandler = () => {
	
```

from above code snippet we use `useEffect()` to call some function that run once when ComponentDidMount (run once because pass the [] to second argument of UseEffect)

```javascript
import React, { useEffect, useState } from 'react';

import Card from '../UI/Card/Card';
import classes from './Login.module.css';
	@@ -11,20 +11,18 @@ const Login = (props) => {
  const [passwordIsValid, setPasswordIsValid] = useState();
  const [formIsValid, setFormIsValid] = useState(false);

  useEffect(() => {
    setFormIsValid(
      enteredEmail.includes('@') && enteredPassword.trim().length > 6
    );
  },[enteredEmail,enteredPassword])

 ...
```
here we can pass argument as array (or dependencies), useEffect will run if dependencies have change
```javascript
useEffect(() => {
    const timeoutHandler = setTimeout(() => {
      console.log("form validating")
      setFormIsValid(
        enteredEmail.includes('@') && enteredPassword.trim().length > 6
      );
    }, 500)
    return () => {
      console.log("Clean up")
      clearTimeout(timeoutHandler)
    } // clean up process run before 2nd++ round
  }, [enteredEmail, enteredPassword])

...
```
when returning function from `useEffect` 
it will be CLEAN UP function that run 
- before next useEffect occur
- after component unmount (or leaves component)
here use to clearTimeout to prevent redundance call of `setFormIsValid`

### Note about where to use `useEffect`
- in `React` function
- top level (in if condition is also not allowed.)