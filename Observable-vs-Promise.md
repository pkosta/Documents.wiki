* Observable vs Promise: Observable are lazy. [Nothing happens until you subscribe to them] Promises are eager. [Even if you call then or not...it will execute]

* We have one operator of Rx/js "toPromise" which converts the observable to promise.

* With Observables, we have very powerful operators --- like a map, catch, throw, or retry(3) etc that we do not get with Promises. And these operators only come into effect when we subscribe to the observable.

* Take Away:

1. You can always convert observables to promises...
2. Prefer Observables
3. They allow reactive programming
4. They provide a bunch of useful operators
5. Observables are lazy.