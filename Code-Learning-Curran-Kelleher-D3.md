# SVG & Canvas
- [Link to course](https://curran.github.io/dataviz-course-2018/)
- [Link to my VizHub](https://vizhub.com/davidvanr21)

Canvas works with pixels and SVG (Scalable Vector Graphics) works with math. SVG, also called a vector, is that it can be endlessly big.

XML-based: looks like html
Works with CSS

Code example
```js
<circle
  cx="120"
  cy="120"
  r="100"
/>
```
Most of the time, you don't have to make all the shapes by yourself, but D3 will do it for you.

Things to keep in mind while coding D3:
- The order of elements matter 

# D3
D3.js is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG and CSS.

Example: make a bar chart the color of the eyes that are shown in the data.

At this moment, D3@6 is the newest version. Always check the version of D3 in your data.

# Let's make a face
To get know with the functions of D3, I started to exercise with a video from Curran Kelleher, called [Let's Make a Face!](https://www.youtube.com/watch?v=-RQWC4I2I1s&ab_channel=CurranKelleher)
```js
import { select } from 'd3';

const svg = select('svg');
svg.style('background-color', 'red');
```

We're going to write code about the size and position of the circle we make. This is possible in very much different ways. To see the difference between the methods, I've wrote them down:
Option 1
```js
circle.attr('r', 500/2);
circle.attr('cx', 960/2);
circle.attr('cy', 500/2);
```
Giving value to individual lines.

Option 2
```js
const width = 960;
const height = 500;

circle.attr('r', height/2);
circle.attr('cx', width/2);
circle.attr('cy', height/2);
```
Create variables so you can change the values faster when you're working on a bigger project.

Option 3 
Because we already have this line of code in our HTML `<svg width="960" height="500"></svg>` we can give that value to our variables. It's defined already in HTML, so we don't need to define it another time in JS.
```js
const width = svg.attr('width');
const height = svg.attr('height');

circle.attr('r', height/2);
circle.attr('cx', width/2);
circle.attr('cy', height/2);
```
`width` and `height` are both strings at the moment. So to change theme into numbers, you can add `parseFloat()`. But it's easier to add a `+` before the svg, this will also turn the string intro a number. It would look something like this:
```js
const width = +svg.attr('width');
const height = +svg.attr('height');

circle.attr('r', height/2);
circle.attr('cx', width/2);
circle.attr('cy', height/2);
```

We see in the code three times the `circle.attr`. When we use the method chain, the code will look something like this:
```js
const circle = svg.append('circle')
  .attr('r', height/2)
  .attr('cx', width/2)
  .attr('cy', height/2);
```
On this way, we can give a lot more values to the circle. For example a fill and stroke:
```js
const circle = svg.append('circle')
  .attr('r', height/2)
	.attr('cx', width/2)
	.attr('cy', height/2)
	.attr('fill', 'yellow')
	.attr('stroke', 'black');
```

D3 had a lot of functions in it. You need to import them when you want them to use. So for this example, we need the "arc" function. [This](https://github.com/d3/d3/wiki) is the link of D3js.org.

The total code will look
```js
// import the d3 possibilities
import { select, arc } from 'd3';

// Pick the SVG element from HTML
const svg = select('svg');

// Control the width and height with one variable
const width = +svg.attr('width'); 
const height = +svg.attr('height');

const g = svg.append('g')
	.attr('transform', `translate(${width/2}, ${height/2})`);

// Big, yellow circle
const circle = g.append('circle')
  .attr('r', height/2)
	.attr('fill', 'yellow')
	.attr('stroke', 'black');

// Eye variables
const eyeSpacing = 80;
const eyeYOffset = -50;
const eyeRadius = 30;
const eyebrowWidth = 60;
const eyebrowHeight = 15;

const eyesGroup = g.append('g')
	.attr('transform', `translate(0, ${eyeYOffset})`);

const leftEye = eyesGroup.append('circle')
  .attr('r', eyeRadius)
	.attr('cx', - eyeSpacing)

const rightEye = eyesGroup.append('circle')
  .attr('r', eyeRadius)
	.attr('cx', + eyeSpacing)

const leftEyebrow = eyesGroup.append('rect')
	.attr('x', -eyeSpacing - eyebrowWidth/2 )
	.attr('y', -60)
	.attr('width', eyebrowWidth)
	.attr('height', eyebrowHeight);

const rightEyebrow = eyesGroup.append('rect')
	.attr('x', eyeSpacing - eyebrowWidth/2 )
	.attr('y', -60)
	.attr('width', eyebrowWidth)
	.attr('height', eyebrowHeight);

const mouth = g.append('path')
	.attr('d', arc()({
    innerRadius: 120,
  	outerRadius: 150,
  	startAngle: Math.PI / 2,
  	endAngle: Math.PI * 3 / 2
        })
       )
```

# Week 2

## Why Visualize Data?

Defining visualisation; computer-based visualization systems provide visual representaion of datasets designed to help people carry out tasks more effectively.

Why: visualisation is 

...

## Making a Bar chart with D3 & SVG

With making a bbar chart, I'm going to practise with D3 data joins, scales and axes. Also:

- Representing a data table in JavaScript
- Creating rectangles for each row
- Using linear and band scales
- The margin convention
- Adding axes

CSV stands for Comma Separated Value

### Representing a data table in JavaScript

Copied and paste the following small dataset in a data.csv file

```jsx
country,population
China,1415046
India,1354052
United States,326767
Indonesia,266795
Brazil,210868
Pakistan,200814
Nigeria,195875
Bangladesh,166368
Russia,143965
Mexico,130759
```

D3 has a function that is able to import a csv file:

```jsx
// import the d3 possibilities
import { select, csv } from 'd3';

csv('data.csv').then(data => {
	console.log(data);
});
```

Its a http request that loads the csv string from data.csv. It also makes it a array of object.

But now the population object is a string, so to transform it to a number we can add the following line of code

```jsx
sv('data.csv').then(data => {
// make it a number
  data.forEach(d => {
    d.population = +d.population;
  });

	console.log(data);
});
```

### Creating rectangles for each row

With the following codeline, we make all the rectangles

```jsx
const render = data => {
	svg.selectAll('rect').data(data)
  .enter().append('rect')
  	.attr('width', 300)
    .attr('height', 300)
};
```

It will look like there's only 1 rectangle

![rect1](https://user-images.githubusercontent.com/50579850/99662523-abf5ac80-2a65-11eb-9c8f-bb71e16ddcdf.png)


![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/62e9e0cb-6e29-4e75-a4af-09a2416805e6/rect1.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/62e9e0cb-6e29-4e75-a4af-09a2416805e6/rect1.png)

But when you open op the inspector, you can see that there is a rectangle for each object. The problem now is that they are having the exact same position values.

![inspectorElements-sameWidth](https://user-images.githubusercontent.com/50579850/99662553-b4e67e00-2a65-11eb-96d5-07675a009840.png)


![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bfbc56f7-93a4-450e-b765-f8a5e0ed59a6/inspector-elements.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bfbc56f7-93a4-450e-b765-f8a5e0ed59a6/inspector-elements.png)

### Using linear and band scales

The D3-function we're going to add in the import code-line is: scaleLiner

<img width="1475" alt="scaleLinear" src="https://user-images.githubusercontent.com/50579850/99662610-c6c82100-2a65-11eb-9da8-5f388b493b1b.png">

Domain: Data space

Range: Screen space

**D3 "max"-function**

I also import "max" which is a D3-function that automatically generates the heighest number for example.

```jsx
const xScale = scaleLinear()
  .domain([0, max(data, d => d.population)]);

console.log(xScale.domain())

// console print: [0, 1415046000]
// it will print the minimum that we've set and the max of the data from the csv file
```

Now at the .range( ) to give an ratio to the charts 

```jsx
const render = data => {
  const xScale = scaleLinear()
  	.domain([0, max(data, d => d.population)])
  	.range([0, width]);

console.log(xScale.range())

// console print: [0, 950]
```

It has to start at zero with a bar chart and we can add "width" to give it the scale we gave to that variable.

⇒ is one row

Now, we want each bar to have it's own width that scales correct with the data from the CSV file. 

```jsx
// previous code

svg.selectAll('rect').data(data)
  .enter().append('rect')
  	.attr('width', 300)
    .attr('height', 300)
```

```jsx
// new code

svg.selectAll('rect').data(data)
  .enter().append('rect')
  	.attr('width', d => xScale(d.population))
    .attr('height', 300)
```

So in this code, we don't want a fixed width but a width that is adjusting to the range.

![inspectorElements-individualWidth](https://user-images.githubusercontent.com/50579850/99662876-21617d00-2a66-11eb-9b06-bd61ce4454ce.png)

Now we want the bars to have a better position so you can each individual.

We add the "scaleband" D3-function to do this

<img width="500" alt="bandScale" src="https://user-images.githubusercontent.com/50579850/99662919-2faf9900-2a66-11eb-8fc4-071c7d725b71.png">

Here we want our domain to be our country. So we let him map each row looking for the value in the object "country"

```jsx
const yScale = scaleBand()
  	.domain(data.map(d => d.country))
  
  console.log(yScale.domain());

// Consolte print: "China", "India", "United States" etc.
```

Also the heights need to be adjusting to the given value. It doesn't be fixed.

```jsx
svg.selectAll('rect').data(data)
  .enter().append('rect')
  	.attr('width', d => xScale(d.population))
    .attr('height', 300)
```

So we change the value of 300 in the codeline to:

```jsx
.attr('height', yScale.bandwidth())
```

Bandwith is the width of each bar individual. Now we have all the individual lines, but they still have the exact same Y-position.

<img width="500" alt="barchartLine" src="https://user-images.githubusercontent.com/50579850/99663048-55d53900-2a66-11eb-82cb-4012da8ee498.png">
So let's change the Y-value. 

```jsx
// svg.selectAll('rect').data(data)
//  .enter().append('rect')
  	.attr('y', d => yScale(d.country))
//  	.attr('width', d => xScale(d.population))
//    .attr('height', yScale.bandwidth())
};
```

![barChart](https://user-images.githubusercontent.com/50579850/99663141-730a0780-2a66-11eb-83df-90c8a9517ada.png)

There's no styling yet.

[This](https://www.notion.so/barChartCode1-bba666b5032d45d1bed69f468d56be0a) is the total code that I have until now:
```jsx
// import the d3 possibilities
import { select, csv, scaleLinear, max, scaleBand } from 'd3';

// Pick the SVG element from HTML
const svg = select('svg');

// Control the width and height with one variable
const width = +svg.attr('width'); 
const height = +svg.attr('height');

const render = data => {
  const xValue = d => d.population;
  const yValue = d => d.country;
  
  const xScale = scaleLinear()
  	.domain([0, max(data, xValue)])
  	.range([0, width]);
  
  const yScale = scaleBand()
  	.domain(data.map(yValue))
  	.range([0, height]);
  
	svg.selectAll('rect').data(data)
  .enter().append('rect')
  	.attr('y', d => yScale(yValue(d)))
  	.attr('width', d => xScale(xValue(d)))
    .attr('height', yScale.bandwidth())
};

// Binnenhalen van CSV data
csv('data.csv').then(data => {
// Omzetten van strings naar numbers
// vermenigvuldigen met 1.000 voor kloppende cijfers
  data.forEach(d => {
    d.population = +d.population * 1000;
  });
	render(data);
});
```

 

### The margin convention

Adding axes

const yAxis = axisLeft(yScale);

yAxis(g.append('g'));

g.append('g').call(axisLeft(yScale));

const yScale = scaleBand()
.domain(data.map(yValue))
.range([0, innerHeight])
.padding(.1);

Add padding for space between the bars