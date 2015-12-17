## Development Environment 
TODO

## API Documentation
The documentation for JavaScript API's is generated from the source code using [JSDoc](http://usejsdoc.org/). To generate and update the published [API documentation](https://eclairjs.github.io/eclairjs-nashorn/docs/jsdoc/):

1. Check out the ````git checkout master```` branch
1. ````mvn package -Pdocs````
1. Commit updated docs to master ````git commit````.
1. Checkout ```git checkout gh-pages````
1. Rebase or merge from master ````git rebase master```` 
1. Commit changes ````git commit````
1. Verify changes were published, open browser to ````https://eclairjs.github.io/eclairjs-nashorn/docs/jsdoc/````
1. When complete checkout master ````git checkout master````.

## Implementation Scorecard
The list of what is yet to be implemented is [here](Implementation-scorecard)