created By @alonttal
#
did some research regarding testing.
It seems to be simplier than i thought. Below I will show some simple example i made.

The library I used is called '**Mocha**'.
I've already added it to package.json as "devDependencies" so you only have to run "npm install" to automatically download it to your project directory.

to run the test run "npm test" from the project directory. This will execute the command:
`mocha tests/*.test.js`
as it is defined in package.json. This command will search all the files in the project's tests directory matching the regex *.test.js and run it.

simple example of a test:

```
it('should succeed', () => {
    if(1 !== 1) {
        throw new Error('it should not happen');
    }
});

```

This is the result after running it:
![image](https://user-images.githubusercontent.com/16474068/33223004-852745c6-d164-11e7-8aa9-c3c3db796836.png)

Inside the it() function should be a short informative description about what the test suppose to check.
for example:
it('should add 2 numbers')
it('should log the user')
it('should add an appartment to the list')

Another example is for asynchronose code. This time we need to pass 'done' to the function argument and call it when we finish the test. Note that if you do not use 'done' the 'it' function might finish before the callback runs which then let Mocha assume that the test has passed. Also notice the 'expect' function call I'm using it is another library called "expect" which helps in writing more readable tests. I will not cover it here.

```
it('should async add two numbers', (done) => {
    utils.asyncAdd(4, 3, (sum) => {
        expect(sum).toBe(7).toBeA('number');
        done();
    });
})
```

the results:
![image](https://user-images.githubusercontent.com/16474068/33223753-6bef5fb0-d16b-11e7-82eb-e4a64199e9a0.png)

The time the tests took is displayed inside the parentheses. This is exceptional! Mocha letting us know that the test took a long time to finish, so something might be laggy in our code.
