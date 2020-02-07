# Jest

***
##  Summary
### 1. What is Jest?
### 2. Advantages 
### 3. Install
### 4. Execute
### 5. Links
***
### 1. What is Jest?
Jest is a delightful JavaScript Testing Framework with a focus on simplicity.
It works with projects using: Babel, TypeScript, Node, React, Angular, Vue and others.
### 2. Advantages 
Snapshots: Make tests which keep track of large objects with ease. Snapshots live either alongside your tests, or embedded inline.
Isolated: Tests are parallelized by running them in their own processes to maximize performance.

Great API: From it to expect - Jest has the entire toolkit in one place. Well documented, well maintained, well good.

Fast and Safe: By ensuring your tests have unique global state, Jest can reliably run tests in parallel. To make things quick, Jest runs previously failed tests first and re-organizes runs based on how long test files take.

Code Coverage: Generate code coverage by adding the flag --coverage. No additional setup needed. Jest can collect code coverage information from entire projects, including untested files.

DOCS AND TALKS: the Jest core team and contributors regularly speak about Jest and Delightful JavaScript Testing.

### 3. Install
1. npm install -D jest
2. npm init -y
3. In package.json, modify the line  
"scripts": {
    "test": "jest"
  },
...

### 4. Execute
npm run test

For more information, check Advantages and Disadvantages of Jest and WDIO:
https://github.com/Aut-training/clickup-aut-wdio/wiki/Pros-and-Cons:-Jest-and-WebDriverIO
### 5. Links
`https://jestjs.io/docs/en/snapshot-testing.html`
`https://www.valentinog.com/blog/jest/`
