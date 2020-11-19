# Lecture October 27 - by Laurens

```js
var myObj = {
  prop1: "val1",
  prop2: "val2"
};
var prop1val = myObj.prop1; // val1
var prop2val = myObj.prop2; // val2
```

```js
const getData = async (url) => {
    const response = await fetch(url)
    const data = await response.json()
    return data}
getData('https://opendata.rdw.nl/resource/t5pc-eb34.json').then(data => {
    const result = filterData(data, 'areaid')
    console.log(result)
})
const filterData = (data, column) => {
    return data.map(result => result[column])
}
```

Als we fetch gebruiken moeten we even achten

Bij .then komt de data eruit

.then is keyword om uit te drukken: als data klaar is EN DAN resultaat

Opslaan van functie in variabele is niet optimaal. 

getData wil je eigenlijk boven hebben

refacte

Refactoren en expanden: code op andere manier schrijven om overizhct te krijgen. Zelfe functionaliteiten op andere manier schrijven

```js
onsole.log("Is it working?")

const endpoint = 'https://opendata.rdw.nl/resource/t5pc-eb34.json'

const getData = async (url) => {
    const response = await fetch(url)
    const data = await response.json()
    return data
}

getData(endpoint).then(data => {
    const result = filterData(data, 'areaid')
    console.log(result)
})

const filterData = (data, column) => {
    return data.map(result => result[column])
}
```

Optimalised:

```js
onsole.log("Is it working?")

const endpoint = 'https://opendata.rdw.nl/resource/t5pc-eb34.json'

getData(endpoint).then(data => {
    const result = filterData(data, 'areaid')
    console.log(result)
})

async function getData(url){
    const response = await fetch(url)
    const data = await response.json()
    return data
}

const filterData = (data, column) => {
    return data.map(result => result[column])
}
```

```js
function filterData(data, column) {
    return data.map(result => result[column])
}
```
Giving an endpoint through selectedColumn:
```js
const endpoint = 'https://opendata.rdw.nl/resource/t5pc-eb34.json'
const selectedColumn = 'areaid'

getData(endpoint).then(data => {
    const result = filterData(data, selectedColumn)
    console.log(result)
})
```
>TIP: Use `console.log()` throughout the code to see what is happening.
```js
getData(endpoint)
  .then(data => {
  console.log('all data: ', data)
  const result = filterData(data, selectedColumn)
  console.log(result)
})
```

Pick out 1 column:
```js
getData(endpoint)
  .then(data => {
  console.log('all data: ', data)
  console.log('one datum: ', data[0])
  const result = filterData(data, selectedColumn)
  console.log(result)
})
```

Dataayyar: het eerste wat ik binnen krijg is dataArray

Benoeming van variabele is heel belangrijk
```js
console.log("Is it working?")

const endpoint = 'https://opendata.rdw.nl/resource/t5pc-eb34.json'
const selectedColumn = 'areaid'

getData(endpoint)
  .then(rdwData => {
  console.log('all data: ', rdwData)
  console.log('one datum: ', rdwData[0])
  const result = filterData(rdwData, selectedColumn)
  console.log(result)
})

async function getData(url){
  const response = await fetch(url)
  const data = await response.json()
  return data
}

// Returns all values for a certain key in an array of data
function filterData(dataArray, key) {
  return dataArray.map(result => result[key])
}
```

Ophalen uit verschillende linkjes:

```js
console.log("Is it working?")

const endpoint = 'https://opendata.rdw.nl/resource/t5pc-eb34.json'
const endpoint2 = 'https://opendata.rdw.nl/resource/t5pc-eb34.json'
const selectedColumn = 'areaid'

getData(endpoint)
  .then(rdwData => {
  console.log('all data: ', rdwData)
  console.log('one datum: ', rdwData[0])
  const result = filterData(rdwData, selectedColumn)
  console.log(result)
})

getData(endpoint2)
  .then(rdwData => {
  console.log('all data: ', rdwData)
  console.log('one datum: ', rdwData[0])
  const result = filterData(rdwData, selectedColumn)
  console.log(result)
})

async function getData(url){
  const response = await fetch(url)
  const data = await response.json()
  return data
}

// Returns all values for a certain key in an array of data
function filterData(dataArray, key) {
  return dataArray.map(result => result[key])
}
```

sync eruit, omgezet naar promises:

```jsx
console.log("Is it working?")

const endpoint = 'https://opendata.rdw.nl/resource/t5pc-eb34.json'
const selectedColumn = 'areaid'

getData(endpoint)
	.then(result => {
  return result.json()
})
  .then(rdwData => {
  console.log('all data: ', rdwData)
  console.log('one datum: ', rdwData[0])
  const result = filterData(rdwData, selectedColumn)
  console.log(result)
})

function getData(url){
  return fetch(url)
}

// Returns all values for a certain key in an array of data
function filterData(dataArray, key) {
  return dataArray.map(result => result[key])
}
```
Begin van function

```jsx
//Returns all uniques values in an array
function listUnique(dataArray){
  //Logica which finds unique values
	return uniqueArray
}
```
TIP!

Maak blueprint van de function:

```jsx
//Beschrijven wat de functie gaat doen
function naam(parameter1, parameter2){
	//Hier komt daadwerkelijke functie
	return valuesOnlyPresentInArray1
}
```

Functie schrijven die lege arrays teruggeeft:

```jsx
const emptyStringsInAreas = naam()
```

Map aan het loggen waarin je niks retirn geeft array met undifened aan

forEach returnt niks, hij voert functie uit voor elk item dat hij tegenkomt

For loopje

Showen in console is "uitprinten"

Functies testen voordat het hem gebruikt en uitgaat van uitkomsten. 

Terminologie kopje in wiki maken

Bovenin alles aanroepen en beneden function aangeven maakt het documet heel overzichtelijk

Terminologie

- Parameter: stukje informatie die een functie meekrijgt. Waarde van parameter kan veranderen

Map heeft 3 parameters: item, index, heler

ForEach

Eindcode

```jsx
//stap 1haal data open van rdw
fetch(url)
// hier moet ik iets met .then doen
//stap 2 selecteer de data die ik interessant

//stap 3 schoon die data op

// Endpoint which returns locations of parking places, including area IDs
const endpoint = 'https://opendata.rdw.nl/resource/t5pc-eb34.json'
const endpoint2 = 'https://opendata.rdw.nl/resource/t5pc-e76b34.json'
const selectedColumn = 'areaid'

getData(endpoint)
	.then(result => {
  	return result.json()
})
 .then(RDWData => {
  	console.log("all data: ", RDWData)
  	console.log("one datum", RDWData[0])
  	const areaIdArray = filterData(RDWData, selectedColumn)
    const usageArray = filterData(RDWData, 'usageid')
		const uniqueUsageValues = listUnique(usageArray)
    console.log("Unique usage values:", uniqueUsageValues)
  
  	const uniqueAreaValues = listUnique(areaIdArray)
    console.log("Unique area values:", uniqueAreaValues)
  
  	const emptyStringsInAreas = countValuesInArray(areaIdArray, "")
    console.log("empty strings in area ids", emptyStringsInAreas)
  
  	// console.log(usageArray, areaIdArray)
})

// Fetches data from a url
function getData(url){
  return  fetch(url)
}

// Returns all values for a certain key in an array of data
function filterData(dataArray, key){
  return dataArray.map(item => item[key])
}

// Returns all unique values in an array
function listUnique(dataArray){
  //logica which finds unique values
  let uniqueArray = []
  dataArray.forEach(item => {
    if (uniqueArray.indexOf(item) == -1)
    {
      uniqueArray.push(item)
    }
  })
  return uniqueArray
}

// Compares two arrays and returns the values that ARe present in array1 but not in array2
function compareArray(array1, array2){
  //Some code here that compares two arrays
	return valuesOnlyPresentInArray1 
}

// Returns the number of times a value is present in an array
function countValuesInArray(valueArray, specificValue){
  let count = 0
  valueArray.forEach(item => {
    if (item == specificValue){
      count ++
    }
  })
  return count
}
```

parametrers

Variabelen die alleen binnen die specifieke function gebruikt kunnen worden

Wanneer je de function aanroept, kan je die arguments meegeven die  gelinkt worden aan de parameters

```jsx
coderen('code')

function coderen(x){
	console.log('ik hou van ' + x)
}
```

Print in console: ik hou van code

Return value

# Lecture November 10 - by Danny

Interactie in D3

Algemene tips

- Statische visualisatie moet vandaag af, dan willen we daarna interactie gaan toevoegen

## Behandelen:

- States
- Events
- Interaction
- ~~Gotchas~~

### States

- Alles kan je met CSS manipuleren. Je kan hover, active en focus etc gewoon gebruiken
- SVG elementen
- Is wel een "goedkope" manier
- ATTR gebruiken om te stylen
- Titel en tekst aan SVG toevoegen

### Events

- Functies die we ook in javascript hebben gebruikt. Eventlistener > je kan referenen naar elementen
- Combineren van functies, attr en CSS:

![eventStyling](https://user-images.githubusercontent.com/50579850/99661407-14dc2500-2a64-11eb-9b49-27f28f497b4a.png)
![eventStyling2](https://user-images.githubusercontent.com/50579850/99661413-160d5200-2a64-11eb-89cf-7473ff2af413.png)

.transition( ) gebruiken voor auto-animate effect

- Animation met D3.transition
- Interpolate: als iets boven 5 is wordt het groen bijv
- CSS cursors aanpassen voor duidelijk interactie gevoel

# Lecture October 26 - by Danny

**API** (Application Programming Interface): exposes data from a database & gives you a response.

REST: Representational State Transfer > ontvangen we als JSON

`SYNC` vs. `ASYNC`

Kost tijd om data uit database te halen

SYNC: allemaal achter elkaar

ASYNC: trim> begint met laden van volgende data wanneer die van daarvoor nog bezig is

Promises: van zichzelf async (can only succeed or fail *once*)

ASYNC/AWAIT: alleen gebruiken als promise duidelijk is

Error handling: make sure you handle errors

# Terminology
- `console printing` is logging code to the console.