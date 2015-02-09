Angular Global Injector is a tool which automatically converts libraries that support RequireJS/Almond into Angular injectables. 

Here's what a standard usage would look like.

1)  Include your js sources

    <!-- jQuery is optional, but if included must be first -->
    <script src="jquery.js"></script>

    <!-- The next 2 scripts must be loaded in this order -->
    <script src="angular.js"></script>
    <script src="angular-global-injector.js"></script>

    <!-- Include all of your other dependencies here -->
    <script src="lodash.js"></script>
    <script src="d3.js"></script>

2) Inject dependencies

    angular
      .module('app')
      .directive(function myDirective($q, _, d3) {
        // The following 2 lines work as expected
        _.map([1,2,3],function (num) { console.log(num); });
        d3.selectAll("p");
      });
    console.log(window.d3); // undefined... Accessible only as an angular injectable
    console.log(window._); // undefined
