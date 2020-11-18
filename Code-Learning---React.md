Quick navigation:
- [The Meaning of Frameworks]()
- [Become a (wanna be) React Developer]()

# The Meaning of Frameworks
So what is the meaning of a framework? What does it do? How does it works?


## Library and Framework
By doing my research I came across very much recourses that talked about a framework as well as a library. So what are the differences between these two things?

A **library** is a set of code that was previously written, that can be called upon when building your own code ([source](https://www.youtube.com/watch?v=LimOOe6I4eo)). Works very good for reusability which is very important inside coding.

A **framework** is a supporting structure when your own code defines the "meat" of the operations by filling out the structure. The framework dictates how your project will be structured. 

## Other

### Regular Expressions (Regex)
I came across a language that is called regular expressions. It's a method to select some type of characters in a way that I've not seen before. Regular expressions are extremely useful for matching common patterns of text such as email addresses, phone numbers, URLs, etc. Almost every programming language has a regular expression library ([source](https://www.youtube.com/watch?v=sa-TUpSx1JA)).

## Most used
Frameworks
- Vue
- Svelte
- Angular
- Django
- Rails
- Express

Libraries
- React
- JQuery
- Lodash
- Redux

# Become a React Developer

_Well, probably not. But let's try it_ 😄 

After doing some research about the meaning of frameworks, I still didn't know exactly what it is good for and why I should use it. So Ralf Zonneveld send a [course](https://www.linkedin.com/learning/react-js-essential-training-2018/what-is-react?contextUrn=urn%3Ali%3AlyndaLearningPath%3A593715e0498e9e9be7fb8506) to me about React that I'm going to watch to expend my knowledge about the React framework. 

Navigate easy to the things I've learned with this course:
- [Kopje 1]()
- [Kopje 2]()
- [Kopje 3]()

Beside there great things I've learned by watching the course, I also practised really good with error handling. I've had many errors while writing the code and it was a great challenge for me to read the errors that came up and clear them.

## Installing create-react-app
First I've added the Google Chrome extension "React Developer Tools" so I can see if websites are using React. With the tool I can inspect these elements.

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

Counter code:
```js
import React, { Component } from 'react'
import { render } from 'react-dom'

console.log('File is running');

let sportData = {
    total: 70,
    powder: 20,
    backcountry: 10,
    goal: 100
}

class SportDayCounter extends Component {
    getPercent = decimal => {
        return decimal * 100 + "%"
    }
    
    calcGoalProgress = (total, goal) => {
        return this.getPercent(total/goal)
    }

    render(){
        const {total, powder, backcountry, goal} = this.props
        return(
            <section>
                <div>
                    <p>Total days: {total}</p>
                </div>
                <div>
                    <p>Powder days: {powder}</p>
                </div>
                <div>
                    <p>Backcountry days: {backcountry}</p>
                </div>
                <div>
                    <p>Goal: {this.calcGoalProgress(total, goal)}</p>
                </div>
            </section>
        )
    }
}

render(
    <SportDayCounter
        total={sportData.total} 
        powder={sportData.powder} 
        backcountry={sportData.backcountry} 
        goal={sportData.goal}/>, 
    document.getElementById('root')
)
```

## Component as a function
We can put the components out of the class to make it a function. Now it gets seperated from the class and you can use it on more places:
```js
import React, { Component } from 'react'
import { render } from 'react-dom'

console.log('File is running');

let sportData = {
    total: 70,
    powder: 20,
    backcountry: 10,
    goal: 100
}

const getPercent = decimal => {
    return decimal * 100 + "%"
}
const calcGoalProgress = (total, goal) => {
    return getPercent(total/goal)
}

const SportDayCounter = ({total, powder, backcountry, goal}) => {
    return (
        <section>
                <div>
                    <p>Total days: {total}</p>
                </div>
                <div>
                    <p>Powder days: {powder}</p>
                </div>
                <div>
                    <p>Backcountry days: {backcountry}</p>
                </div>
                <div>
                    <p>Goal: {calcGoalProgress(total, goal)}</p>
                </div>
        </section>
    )
}

render(
    <SportDayCounter
        total={sportData.total} 
        powder={sportData.powder} 
        backcountry={sportData.backcountry} 
        goal={sportData.goal}/>, 
    document.getElementById('root')
)
```

## Compose components
It's a strong function that we can render a component multiple times. But simply put them two times inside the render call, we'll get an error. So this is not possible:
```js
render(
    <Library />,
    <Library />,
    document.getElementById('root')
)
```

But this will work:
```js
render(
    <div>
        <Library />
        <Library />
    </div>,
    document.getElementById('root')
)
```

We can also call a component inside another component. With this we can repeat a particular pattern.
```js
import React, { Component } from 'react'
import { render } from 'react-dom'

console.log('File is running');

const Book = ({title, author, pages}) => {
    return (
        <section>
            <h2>{title}</h2>
            <p>By: {author}</p>
            <p>Pages: {pages}</p>
        </section>
    )
}

const Library = () => {
    return (
        <div>
            <Book title="Davinci Code" author="Dan Brown" pages={364}/>
            <Book title="Het Bernini Mysterie" author="Dan Brown" pages={412}/>
            <Book title="Oorsprong" author="Dan Brown" pages={334}/>
        </div>
    )
}

render(
    <Library />,
    document.getElementById('root')
)
```
This code will show this in the browser:

![reactC-5](https://user-images.githubusercontent.com/50579850/99519423-28b75680-2992-11eb-84e0-a3c834d15382.png)


But in a real-world-scenario we have an array dataset with all the data we want to use. So to use a data from an array, we can use this code:
```js
import React, { Component } from 'react'
import { render } from 'react-dom'

let bookList = [
    {"title": "Davinci Code", "author": "Dan Brown", "pages": 364},
    {"title": "Het Bernini Mysterie", "author": "Dan Brown", "pages": 412},
    {"title": "Het Bernini Mysterie", "author": "Dan Brown", "pages": 412}
]

console.log('File is running');

const Book = ({title, author, pages}) => {
    return (
        <section>
            <h2>{title}</h2>
            <p>By: {author}</p>
            <p>Pages: {pages}</p>
        </section>
    )
}

const Library = ({books}) => {
    return (
        <div>
            {books.map(
                (book, i) => 
                    <Book
                        key={i} 
                        title={book.title}
                        author={book.author}
                        pages={book.pages}/>
            )
            }
        </div>
    )
}

render(
    <Library books={bookList} />,
    document.getElementById('root')
)
```

A few things about this new line of code:
- There's made a new variable with all the data inside of it, just like a regular dataset. 
- `const Book = ()` has stayed the same. This is because we still want the same elements to be visual in the browser.
- The Higher Order Function `books.map()` is used to map each object in the bookList array.
- The `key={i}` is used to prevent an error that says that each child in an array should have a unique "key" prop.

## State
Change the ... from a component to a ES6 class.

This line of code is a true/false state: `{this.state.open ? "open" : "closed"}`. It actually says: if `this.state.open = true` then show "open", if not `:` return "closed"