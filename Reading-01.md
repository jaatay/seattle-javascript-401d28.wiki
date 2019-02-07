#Node
-Node.js allows JS to be used outside of the browser. This can include the back end of applications such as servers and APIs. Node can be run and tested from inside the command line, making it very useful for the building and testing of applications which either do not have a front end currently, or will not have a front end. For example, building an API which will eventually be consumed by a separate front-end application. Node was initially designed, according to the readings, to make asynchronous programming easy and convenient. Since JS does not inherently have a built in way to manage the input and output flow of data, it became necessary for a tool like node to be used, once browser applications became more and more complicated.

Node can be initialized and used via the command line. For example, if you have a file named index.js with some code, or some tests, with console.log() outputs, the code can be run with a simple command line of:

$ node index.js

This will run the file, and input any console logs to the terminal window. It will also run any packages or tests, such as Jest, along with corresponding results.

Modules can be used between files in node, by defining within the code using the "require" and "export" keywords. This allows developer control over "separation of concerns," able to identify the data that is exported outside of specific files, and uses node to import data to other files within the application, by "requiring" the files.

Additional modules in this way can be used from third party sources through the Node Package Manager (NPM). This is also something wholly run through the terminal by:

npm i somePackage --save-dev, or
npm i -G somePackageIWantGlobally

#ES6 Features
-As mentioned in previous class discussions, there are many additional features in ES6. The primary one we have worked with so far is arrow functions, which is a new syntax available that increases the readability of code and reduces the complexity.

For example, writing a function before could be done like this:

const myFunction(paramters){return something;}, or

const myFunction = function(parameters){return something;}.


Arrow functions reduce this to:

const myFunction = () => return something single line; (for no parameters) or

const myfunction = (paramter a, parameter b) => {
do something;
return something;
}

Along with arrow functions are the introduction of OOP concepts through the new Class object. This allows JS to mimic OOP languages such as C# by allowing the creation of classes, and the extension of objects derived from that class. This is done through the "extend" and "super" keywords, in combination with the "class" keyword. 

#TDD
-Test Driven Development (TDD), is also known as red, green, refactor. This is a programming paradigm where the tests are written first, and the code written to match the tests. While it can potentially take longer, this helps prevent exceptions because the code is written in such a way that the tests must pass before more functional code is written.

The way TDD works is first to write a test. For example, if coding some kind of application that identifies users by email addresses, one could write a test that that checks whether the user input field is empty. With the test written first, it will not pass, since there is no actual code being written for this function. That fulfills the "red" stage in red, green, refactor. Next, one would write code that makes the test pass, so in our example, code would be written to submit the user input. Once the test passes, the code then can either be refactored, or another test written. For the example of validating a user input field, additional tests could be written to consider if the user input field includes a valid email address, catches the exception of an empty field, a series of random numbers, or limiting the amount of characters. 

The idea is to write the tests in such a way that, whether immediately, or as the application expands, the tests will be able to account for exceptions that occur in that part of the code. Using our example above, if farther along in the application development, some kind of code accidentally altered the input field to be a null value, then the test would catch it, and allow for an easier tracking, identification, and correction of the exception. Had TDD not occurred, the error might not be discovered until much later.

