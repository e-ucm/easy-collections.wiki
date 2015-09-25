Deployment can be quite easy if you follow these steps.


### Some dependencies ###

Before we start running some scripts you will need to have installed some dependencies.

#### MongoDB ####

Start by downloading the [current stable MongoDB release](https://www.mongodb.org/downloads) and reading through the [MongoDB Node.js getting started guide](https://docs.mongodb.org/getting-started/node/).

#### NodeJS ####

Used as the base technology of this module. Go to its [download](https://nodejs.org/en/download/) page and follow the steps described there. This should have installed also the [Node Package Manager (npm)](https://www.npmjs.com/) needed to continue with the next steps.


### Deployment commands ###

Now that you have MongoDB, you should launch its daemon before continuing with the next steps.

Assuming you already have forked the repository on http://github.com/e-ucm/easy-collections, you will need to open a console inside the cloned repository folder and run some commands.

Take a look at the [available scripts](https://github.com/e-ucm/easy-collections/blob/master/package.json#L17) for a better understanding of the next commands.

#### Install ####

`npm install`

Will automatically download and install all the aditional [dependencies](https://github.com/e-ucm/rage-analytics-backend/blob/master/package.json#L3) required by this module so that we can run it correctly.

#### Test ####

`npm test`

It's a good practice to run this command before deploying the service. If every test has passed you have a good indicator that everything might work properly.

If you want to [contribute](https://github.com/e-ucm/easy-collections/wiki/Contributing) with pull requests you should always run this command prior to creating the pull request to assure that your changes haven't broken any tests. [Travis CI](https://travis-ci.org/e-ucm/easy-collections) will automatically do this for you when the pull request is created. If the tests aren't passed successfully the pull request will not be considered ready and won't be accepted.


### Importing this library ###

In order to import this module as a library for your JavaScript project all you need to do is add `"easy-collections": "e-ucm/easy-collections"` inside the `"dependencies"` (or `"devDependencies"`) section of your `package.json` file. [Node Package Manager (npm)](https://www.npmjs.com/) should automatically download the module inside the `node_modules` folder the next time you run `npm install` so that you can start using it like this.
```javascript 
var Collection = require('easy-collections');
```

You can see an import example [here](https://github.com/e-ucm/rage-analytics-backend/blob/master/package.json#L26).

Congratulations, you've finished deploying easy-collections module!