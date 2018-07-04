The circulation module follows a state chart:

- [[PDF format|https://github.com/rero/reroils-app/blob/master/documentation/circulation_statechart/circulation_item_statechart.pdf]]
- [[the sources (graffle)|https://github.com/rero/reroils-app/blob/master/documentation/circulation_statechart/circulation_item_statechart.graffle]]

It is implemented:

- into the `Class Item()` of `reroils-data/reroils_data/items/api.py` for the back end.
- into the `item.ts` file of the `reroils-circulation-ui` module for the front end.


## Installation

```
$ mkvirtualenv [virtualname] && cdvirtualenv
$ npm install --prefix $VIRTUAL_ENV -g @angular/cli
$ mkdir src && cd src
$ git clone git@github.com:rero/reroils-circulation-ui.git
$ cd reroils-circulation-ui
$ npm install

# to start the server:
$ npm start

# to access the running app
http://localhost:4200
```

## Deployement into reroils-app

[to be completed]
