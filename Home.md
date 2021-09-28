<p align="center">
   <img src="https://cdn-icons-png.flaticon.com/512/355/355980.png" alt="Logo" width="80">
</p>

  <h3 align="center">Map's Wiki</h3>

  <p align="center">
    <a href="https://github.com/manuelalferez/map/issues">Report Bug</a>
  </p>



<details open="open">
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#resources">Resources</a></li>
    <li><a href="#bugs">Bugs</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>




## Introduction

What we want to cover with wiki are two things: 

* Reference where to get learning resources. 
* Write down the bugs while we were working with the project.

## Resources 

You can jump without any problem to the [Google Maps API documentation](https://developers.google.com/maps/documentation/javascript/overview), and you will find all the documentation perfectly written. 

I highly recommend that you check out the [tutorials](https://developers.google.com/maps/documentation/javascript/tutorials) and get your hands dirty. 

In according to which cases, it may be convenient to have on hand the description of classes:

* [Map](https://developers.google.com/maps/documentation/javascript/reference/map#MapTypeRegistry)
* [Data](https://developers.google.com/maps/documentation/javascript/reference/data#Data) 

## Bugs 

<h3 align="center">"Uncaught SyntaxError: Cannot use import statement outside a module"</h3>

**Replicating the error**

```html
// File: index.html

<script src="./src/index.js"></script>
```

```js
// File src/index.js

import { data } from "../data/data.js";
```

**Solution**

First of all, you need to include `type="module"` in the  `<script/>` element, to declare this script as a module. To import the `index.js` script, we use this:

```html
// File: index.html

<script type="module" src="./src/index.js"></script>
```

**Reference**

* [JavaScript Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)

<h3 align="center">Uncaught InvalidValueError: initMap is not a function</h3>

**Replicating the error**

```````html
// File: index.html

<script
    src="https://maps.googleapis.com/maps/api/js?key=API_KEY&callback=initMap&v=weekly"
    async
></script>
```````

```js
// File: src/index.js

import { data } from "../data/data.js";

let map;

function initMap() {
  map = new google.maps.Map(document.getElementById("map"), {
    zoom: 14,
    center: { lat: 37.94977521934078, lng: -4.208680637460683 },
  });

  // Here we do something with data
}
```

And we have a file structure as follows:

```
index.html
data/
		data.js
src/
    index.js
```

**Solution**

The order in which our code is loaded is:

```
0) index.html
1) data.js
2) index.js
3) initMap
```

So when we try to call the `initMap` function, it doesn't exist.

You should remove the `callback=initMap` and explicitly call it in our `index.js`, having as result something as follows: 

```html
// File: index.html

<script
    src="https://maps.googleapis.com/maps/api/js?key=API_KEY&v=weekly"
    async
></script>
```

```js
// File: src/index.js

import { data } from "../data/data.js";

let map;

function initMap() {
  map = new google.maps.Map(document.getElementById("map"), {
    zoom: 14,
    center: { lat: 37.94977521934078, lng: -4.208680637460683 },
  });

  // Here we do something with data
}

initMap();
```

**Reference**

* [Google Maps - Uncaught InvalidValueError: initialise is not a function](https://stackoverflow.com/questions/38369151/google-maps-uncaught-invalidvalueerror-initialise-is-not-a-function/38371636)

## Contact

You can always contact me via [Telegram](https://t.me/manuelalferez) if you want to talk more about the project 😊

