## Frontend Tests

* We use Jasmine framework to write tests. To learn Jasmine syntax go [[here|http://jasmine.github.io/2.3/introduction.html]].
* Name your tests with the .spec.js postfix, e.g. `maze.drv.js` -> `maze.drv.spec.js`
* Place your tests in the SAME directory, as the tested file
* To learn how to test Controllers, Filters and Directives, go [[ here | https://docs.angularjs.org/guide/unit-testing ]].
* To learn mocking the objects go [[ here | http://bendetat.com/karma-and-mocha-for-angular-testing.html ]].
* Divide tests to more describe blocks
* use `make test-frontend` to run tests

### Testing filter
    describe('Testing the specified filter', function() {

     // load the angular module, which contains the filter
     beforeEach( module('moduleName'));

     it('Bief description of test',
         // IMPORTANT: append 'Filter' to the name of the filter
         inject(function(nameOfFilterFilter) {
       // prepare data
       var variable1 = 4;
       var variable2 = 5;
       expect(nameOfFilterFilter(variable1, variable2)).toBe(variable1 * variable2);
     }));
    });


## Backend tests
TBA