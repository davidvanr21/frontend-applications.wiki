After doing some research about the meaning of frameworks, I still didn't know exactly what it is good for and why I should use it. So Ralf Zonneveld send a course to me about React that I'm going to watch to expend my knowledge about the React framework.

# Rea

- I've added the Google Chrome extension "React Developer Tools" so I can see if websites are using React. With the tool I can inspect these elements.

## Installing create-react-app
Within the terminal I can download this by using the following code-line: `sudo nom install -g create-react-app` 

With using the `-g` we made sure that React is installed globally so we can use it in every project we want.

I made a directory where I called the `create-react-app` so it installed React in that place. After that I've set `npm start` and it made a localhost:3000 where React was running on. In my `package.json` I can see the version of the React I installed.
```js
    "react": "^17.0.1",
    "react-dom": "^17.0.1",
    "react-scripts": "4.0.0",
```
This version is more recent then the one that is used in the course, so hopefully this is not a problem. Version used in the course:
```js
    "react": "^16.5.2",
    "react-dom": "^16.5.2",
    "react-scripts": "2.0.5",
```

We work in the `src` directory inside the files. 

## Writing my first React lines 🎉 

```js
// Import React to use the functions
import React from 'react'
import ReactDOM from 'react-dom'


const title = React.createElement(
    'h1',
    {id: 'title', className: 'header'},
    'Hello World'
)

ReactDOM.render(
    //WHAT do we want to render
    title,
    //WHERE do we want it to render
    document.getElementById('root')
)
```

Now I'm going to add a style to the title, but I want to keep the code clear and clean. So to do that, I make a separate variable to define this values. This looks almost the same as CSS but it's written within a `JS` file.
```js
var style = {
    backgroundColor: 'orange',
    color: 'white',
    fontFamily: 'Arial',
    fontSize: '3em'
}
``` 

To add this style to the title, we can add the `var style` to the style of the element:
```js
{id: 'title', className: 'header', style: style},
```
This is what I've made with the code:
![reactC-3](https://user-images.githubusercontent.com/50579850/99396419-036b0f80-28e2-11eb-811c-11a5ea57e543.png)

### JSX

With the `React.createElement` it's very easy to make elements en customise them. But let's find out how we can improve these lines of code to a more simplified code.
Old:
```js
const title = React.createElement(
    'ul',
    {id: 'title', className: 'header', style: style},
    React.createElement(
        'li',
        {},
        'item on our list'
    )
)
```
New:
As you can see we can use tag-based syntax (like HTML) in the JS file
```js
ReactDOM.render(
    <div style={style}>
        <h1 id="heading-element">Hello World</h1>
        <p>We're glad you're here!</p> 
    </div>,
    document.getElementById('root')
)
```

### Component based structure
"Component based structure is the reason why React is so populair. We can create an UI by creating and nesting a collection of component." Let's find out what this all means.

> `render()` is one of the most important things within a component because it describes what we want to render the the DOM. Also, all the components need to be **capitalised**.

Using the component-method, we have a whole other code again, but showing the same message:
```js
import React from 'react'
import ReactDOM from 'react-dom'

class Message extends React.Component {
    render(){
        return(
            <div>
                <h1>Hello World</h1>
                <p>We're glad you're here!</p>
            </div>
        )
    }
}

ReactDOM.render(<Message />, document.getElementById('root'))
```

### React Props
We can make the message dynamic by using React Props. The code will then look like:
```js
import React from 'react'
import ReactDOM from 'react-dom'

class Message extends React.Component {
    render(){
        return(
            <div>
                <h1 style={{color: this.props.color}}>
                    {this.props.msg}
                </h1>
                <p>I'll check back in {this.props.minutes} minutes</p>
            </div>
        )
    }
}

ReactDOM.render(
    <Message color="blue" msg="how are you?" minutes={5}/>, 
    document.getElementById('root')
)
```
This is what we'll see:

![reactC-4](https://user-images.githubusercontent.com/50579850/99402675-e3d7e500-28e9-11eb-97d5-72079d9f9f26.png)


## Creating a counter

> **Importing elements** does make the code a little bit cleaner. If we import component like this: `import React, { Component } from 'react'`. We can change `React.Component` to just `Component`.
