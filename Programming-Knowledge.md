Welcome to the **Whitney Kimberly Harris McKinsey** profile wiki!
This is is dedicated to collecting programming knowledge across media and platform from my personal development. It is free for everyone.

***

### Work queue API
The master work queue expects the ambassador to implement the following URLs:
* GET http://localhost/api/v1/items
* GET http://localhost/api/v1/items/<item-name>

You might wonder why we include a v1 in the API definition. Will there ever be a v2 of this interface? It may not seem logical, but it costs very little to version your API when you initially define it. Refactoring versioning onto an API without it, on the other hand, is very expensive. Consequently, **it is a best practice to always add versions to your APIs** even if you’re not sure they will ever change. Better safe than sorry.

12 April 2019

***

### CSS Notes
Example for setting media query inside css selector 

`ion-popover {`

  `.popover-content {`

    `@media only screen and (max-width: 413px) { --width: 300px; }`
    `@media only screen and (min-width: 414px) and (max-width: 575px) { --width: 340px; }`
    @media only screen and (min-width: 576px) { --width: 500px; }
    --background: var(--ion-color-step-0);

  `}`

`}`

***
