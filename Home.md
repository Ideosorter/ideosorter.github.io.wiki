## Adding Results
in scripts/json/results.js
```javascript
"potatolover" /* reference id */ : {
    "result": "You're a Potato lover" /* display text */,
    "desc": "Someone who loves potatoes." /* description */
}
```
## Adding Buttons
in scripts/json/buttons.js
```javascript
"potato" /* reference id */ : {
    "text": "I love potatoes!" /* button text */,
    "color": "#b79268" /* button color */
}
```
## Adding Questions
in scripts/json/questions.js
```javascript
"example_question" /* reference id */ : {
    "question": "Do you like potatoes?" /* display text */,
    "answers": [ /* possible answers (buttons) to show */
        "potato",
        "nopotato"
    ],
    "results": { /* for answers that result in results being shown */
        "potato" /* the answer for which this applies */ : "potatolover" /* the result to be shown */,
    },
    "nextquestion": { /* for answers that result in another question being showed */
        "nopotato" /* the answer for which this applies */ : "example_question2" /* the question to be shown */,
    }
}
```