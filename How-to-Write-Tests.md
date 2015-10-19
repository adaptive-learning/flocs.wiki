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

* For backend unit testing, we use Python standard library module `unittest` and Django module `django.test` (which provides some subclasses of the standard `unittest.TestCase`, e.g. to allow for interaction with DB in isolation).
* Name your tests with the `test_{module}.py`, where `{module}` is name of the module you are unit testing, e.g. `test_task_model.py`. (This is important for tests to be automatically discovered.)
* Place the test file in the same directory as the tested file.
* Read [introduction to writing and running tests in Django](https://docs.djangoproject.com/en/1.8/topics/testing/overview/).
* For motivation for automated testing and examples of some tests, see [Django tutorial 05](https://docs.djangoproject.com/en/1.8/intro/tutorial05/).
* For testing of views, testing with live server, fixture loading, skipping tests and more see [Django testing tools](https://docs.djangoproject.com/en/1.8/topics/testing/tools/)
* Use `make test-backend` to run all backend tests. (If you want to run just some test, you will need `./manage.py test` command.)