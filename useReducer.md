using Reducer when there are two state value that relate to each other (or you have the complex state!)
in this example we use it with `email` and `password` that has state value and isValid
following code will provide only Email section (can view full source code in [git](https://github.com/sovernut/react-side-effect))
```javascript
import React, { useEffect, useReducer, useState } from 'react';

const emailReducer = (state, action) => {
  if (action.type === 'USER_INPUT') {
    return { value: action.val, isValid: action.val.includes('@')}
  }
  if (action.type === 'INPUT_BLUR') {
    return { value: state.value, isValid: state.value.includes('@')}
  }
  return { value: '', isValid: false }
}

const [emailState, dispatchEmail] = useReducer(emailReducer, { value: '', isValid: false })

const emailChangeHandler = (event) => {
  dispatchEmail({type: 'USER_INPUT', val: event.target.value});
  setFormIsValid(emailState.isValid && passwordState.isValid);
}

 const validateEmailHandler = () => {
    dispatchEmail({type: 'INPUT_BLUR'})
 };

...
// JSX
<input type="email" id="email" value={emailState.value} onChange={emailChangeHandler} onBlur={validateEmailHandler} />

...

```
`useReduce` input 2 arugments 
- reducer which is logic to handle action
  - state = previous state data
  - action = object that pass when calling dispatch
- initial state

useReduce also return 2 variables as same as `useState`
  - State
  - dispatch function use to call to do something with state

and you could combine it with useEffect to set validation of form as following code..
```javascript

...

const { isValid: emailIsValid } = emailState;
const { isValid: passwordIsValid } = passwordState;

  useEffect(() => {
    const timeoutHandler = setTimeout(() => {
      console.log("form validating")
      setFormIsValid(
        emailState.isValid && passwordState.isValid
      );
    }, 500)
    return () => {
      console.log("Clean up")
      clearTimeout(timeoutHandler)
    } // clean up process run before 2nd++ round
  }, [emailIsValid, passwordIsValid])
```