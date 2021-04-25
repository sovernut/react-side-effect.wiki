normally we can use `useRef` with html element but for react component we have to use `forwardRef` with `ImperativeHandle` inorder to use useRef
Firstly, create the Input component with `React.forwardRef` function

first option is to forward ref directly to html element
```javascript
import React from 'react'
import classes from './Input.module.css'

const Input = React.forwardRef((props, ref) => {
    return (
        <div
            className={`${classes.control} ${props.isValid === false ? classes.invalid : ''
                }`}
        >
            <label htmlFor={props.id}>{props.label}</label>
            <input
                ref={ref} // <--- forward ref directly to input 😲
                type={props.type}
                id={props.id}
                value={props.value}
                onChange={props.onChange}
                onBlur={props.onBlur}
            />
        </div>
    )
})

export default Input
```

the second option is to use `useImperativeHandle` to customize of key that parent accesses this component
```javascript
import React, { useRef, useImperativeHandle } from 'react'
import classes from './Input.module.css'

const Input = React.forwardRef((props, ref) => {
    const inputRef = useRef(); // <--- this inputRef is for <input> HTML element

    const activate = () => {
        inputRef.current.focus() // <--- activate can focus the input element 😍 
    }

    useImperativeHandle(ref,() => { // <--- forward ref from Parent to this component
        return {
            focus: activate // <--- when parent call focus() the activate function will be called 😋
        }
    });

    return (
        <div
            className={`${classes.control} ${props.isValid === false ? classes.invalid : ''
                }`}
        >
            <label htmlFor={props.id}>{props.label}</label>
            <input
                ref={inputRef}
                type={props.type}
                id={props.id}
                value={props.value}
                onChange={props.onChange}
                onBlur={props.onBlur}
            />
        </div>
    )
})

export default Input
```

And here is how parent look likes 
```javascript
// emailInputRef
const emailInputRef = useRef();

...

// using emailInputRef
 const submitHandler = (event) => {
    event.preventDefault();
    if (formIsValid) {
      authContext.onLogin(emailState.value, passwordState.value);
    } else if (!emailIsValid) {
      emailInputRef.current.focus();
    } else {
      passwordInputRef.current.focus();
    }
  };

...

// JSX
 <Input
          ref={emailInputRef}
          id="email" label="E-Mail" type="email"
          isValid={emailIsValid}
          value={emailState.value}
          onChange={emailChangeHandler}
          onBlur={validateEmailHandler} />
```