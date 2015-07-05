## What is Doobie?

Frameworks like Angular.js are opinionated and bring you a lot of stuff besides data-binding. Modules, dependency injection, services, routes, directives... the list goes on. What if you just want data-binding?

Doobie likes to keep it simple. It is a *library*, not a *framework*. Don't need to bother trying to classify Doobie as MVC, MVVM, MVW... just pass your object model to Doobie and let it do the magic. If you're developing a simple web app, an internal tool for you or for your company, Doobie is probably the guy for you. You don't need a big, fancy framework; you just need something simple that fucking binds your model to your view. Period.

## Doobie is efficient

When Angular.js detects something on your model has changed, it doesn't care if it was a single property. It acts as if the whole model has changed and everything in the view will get checked again. Forget it if you have many bindings on the screen - it will be [very slow](http://blog.scalyr.com/2013/10/angularjs-1200ms-to-35ms/).

Doobie is smart and will check only the elements that are really needed. Besides, if you want some custom behavior, e.g., "when properties `foo` or `bar` changes, I want you to call my function `doStuff`":

    var myModel = {
      foo: 'some value',
      bar: 123,
      doStuff: function(foo, bar) {
        // do stuff
      }
    }

Doobie will recognize dependencies based on the function's parameter names. You can even bind the function's result to some element:

    <span doobie="doStuff"></span>

And that element's contents will be filled with the value returned from it. You can even alter your model from inside your function. Your model you be accessible via `this`:

    doStuff: function(foo, bar) {
      if (this.foo = 'some value') {
        this.bar = 123
      }
      if (this.bar == 1337) {
        this.bar = 1138;
      } 
    }

You may think: "Ha! You're changing `this.bar` from inside the function and the function itself depends on it. Your function will be called over and over again!". Well, Doobie already thought about it. It will only trigger the bind if the new property's value is different from the previous one, so no infinite loops here.

