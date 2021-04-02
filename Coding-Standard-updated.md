# Coding Standards:
## Naming Conventions:

Variable Name:In  javascript a variable name should be meaningful.variable name must start with a letter or the underscore character. A variable name cannot start with a number. A variable name can only contain alpha-numeric characters and underscores (A-z, 0-9, and _ ).Therefore, JavaScript variables with lowercase and uppercase characters are different. It shouldn't be necessary to add a comment for additional documentation to the variable because it is self-descriptive.


### good examples:

var firstName = 'shohag';

let first_name = 'nahid';

### bad examples:

var firstname = 'shafin';

const n = 'nur';

var FIRST_NAME = 'khorshed';

let and const are block scoped.The value of a constant can't be changed through reassignment, and it can't be re-declared.

const husband = 'Elias Kanchon';

// husband = 'omar sani'; //we can not reassign the value of husband

console.log(husband);


## Method Name:

Function names follow the same rules as other labels in javascript . A valid function name starts with a letter or underscore, followed by any number of 

letters, numbers, or underscores.

### Function expressions:

// anonymous function expression

var anonymous = function() {

  return true;

};

// named function expression

var named = function named() {

  return true;

};






