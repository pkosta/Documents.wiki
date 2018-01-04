The concept of Event Loop:

`
console.log('Starting app');

setTimeout(() => {
   console.log('Inside of callback');
}, 2000);

setTimeout(() => {
   console.log('Second inside of callback');
}, 0);

console.log('Finishing app');

Output

> Starting app

> Finishing app

> Second inside of callback

> Inside of callback
`