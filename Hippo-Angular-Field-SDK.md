# Hippo CMS Angular Plugin SDK
The Hippo CMS Angular Plugin SDK is provided to your Angular application automatically, providing various utility methods that can be used to communicate with the CMS and the underlying code.

## Using the Angular Plugin SDK
First, the application module should have been setup to have a dependency on the SDK module, like this:

```javascript
var app = angular.module('newsRoomApp', ['ngMaterial', 'hippoAngularSDK']);
```

Whenever the Hippo CMS plugin renders the HTML, it will wrap the configured directive with another directive. This directive provides a controller that can be required by the plugin directive, like this:

```javascript
app.directive('plugin', function () {
    return {
      restrict: 'A',
      require: '^^hngSdk',
      scope: {},
      templateUrl: 'url',
      link: function (scope, elem, attrs, ngSDK) {
        // Do magic here
      }
    }
  }
);
```
