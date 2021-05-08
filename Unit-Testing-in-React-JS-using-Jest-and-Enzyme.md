# ****Why Should You Use Test-Driven Development (TDD) for ReactJS?****


If you have worked with ReactJS, then you probably know that code grows really fast in ReactJS. The code gets filled up with a lot of complex conditions due to service calls and change of state.

Every component of your React application that lacks unit tests becomes a legacy code which is very difficult to maintain. Although we can add unit tests after we create the production code, it will be very risky as some scenarios can get overlooked which will cause the issue at the production stage.

## ****Setting Up The Environment for Test-Driven Development (TDD)****
The most important thing to do first is to set up the environment for writing and running our tests.

We need testing frameworks like Jest and Enzyme for implementing our test codes.

****Setting Up the Environment for TDD****
For this tutorial, we are using the following versions –

1
{
2
  "react": "16.8",
3
  "enzyme": "3.9",
4
  "jest": "24.5.0",
5
  "jest-cli": "24.5.0",
6
  "babel-jest": "24.5.0"
7
}

## Unit Testing With Jest
Jest is an open-source testing framework created by Facebook. Jest offers the best integration with ReactJS including a command line tool for test execution.

Jest offers a set of matchers which makes assertions easy to read and allows us to create mock functions with zero configuration.

Jest also offers “snapshot testing” to verify the component rendering result.

****For unit testing with Jest, first, install Jest using the following command –****

1
$ npm install -save-dev jest
After installing Jest, add the following lines to your package.json file –

1
{
2
 "scripts": {
3
  "test": "jest",
4
  "test:watch": "npm test -- --watch"
5
 }
6
}

## ****Unit Testing with Enzyme****
Enzyme is also an open-source testing framework which is maintained by Airbnb. It is easier to assert, manipulate, and traverse React components in Enzyme.

You can use any of the testing frameworks but it is generally better to go with Jest as it offers all the required tools for unit testing and it is being used by Facebook in all its javascript codes.

**For unit testing with Enzyme, first, install Enzyme using the following command:**

1
$ npm i-save-dev enzymeEnzyme API
To render React components and to retrieve specific nodes, you need to focus on Enzyme API. There are three ways to render a React component.

Shallow Rendering
Shallow rendering is used to ensure that your tests aren’t asserting on the behavior of child components and is also useful to constrain yourself from testing a component as a unit.

Import

1
import { shallow } from 'enzyme';
Full Rendering
Full rendering, or Full DOM rendering, is best for use cases that require interaction between components and DOM APIs. Full rendering is also useful in use cases where the test components are wrapped in higher order components.

For Full rendering, it is required that the full DOM API is available at global scope. So you need a browser environment to run Full DOM rendering.

If you do not want to run the test inside a browser you can use jsdom library which is a headless browser implemented in JavaScript.

As in full rendering, components are actually mounted in the DOM, which means they can affect each other (if they are using the same DOM).

Import

1
import { mount } from 'enzyme';


Static Rendering
Static rendering uses the render function to generate HTML from a React tree.

The render function returns the similar output when compared with other Enzyme rendering methods such as shallow and mount but it uses a third-party library Cheerio for parsing and traversing HTML.

Import

1
import { render } from 'enzyme';
****Creating a React.js Component Using TDD****

The very first step is to create a failing test which will try to render the ReactJS component using shallow rendering:

1
// ComponentName.test.js
2
import React from 'react';
3
import { shallow } from 'enzyme';
4
import ComponentName from './ComponentName;
5
describe("ComponentName", () => {
6
  it("should render my component", () => {
7
    const wrapper = shallow(<ComponentName />);
8
  });
9
});
So when you run the test, you will get the following error:

"ReferenceError: ComponentName is not defined."

After creating the failing test, we will create the ReactJS component using the basic syntax which will make the test pass:

1
// ComponentName.js
2
import React from 'react';
3
​
4
export default class ComponentName extends React.Component {
5
  render() {
6
    return <div />;
7
  }
8
}


Next, we need to make sure that our ReactJS component renders a predefined UI layout using the Jest toMatchSnapshotfunction.

Jest will automatically create a snapshot file [myTestFileName].snap under _snapshots_ folder. This file basically represents the UI layout we are expecting from the rendering of our ReactJS component.

However, as we are trying to implement a pure Test Driven Development (TDD), we first need to create the file and then call the toMatchSnapshotfunction.

This doesn’t mean that executing the toMatchSnapshotfunction first and then seeing the results in the snapshot file is not a valid option.

However, to execute a pure TDD, we need to learn the structuring in snapshot files.

So first, we create the ComponentName.test.js.snap file.

1
//__snapshots__/ComponentName.test.js.snap
2
exports[`ComponentName should render initial layout 1`] = `
3
Array [
4
<div>
5
    <input
6
         type="number"
7
    />
8
</div>,
9
]
10
`;


After this, we create the unit test that will validate that the snapshot matches the component child elements.

1
// ComponentName.test.js
2
...
3
it("should render initial layout", () => {
4
    // when
5
    const component = shallow(<ComponentName />);
6
    // then
7
    expect(component.getElements()).toMatchSnapshot();
8
});


Now we consider that components.getElements is the result of the render method.

Now we pass these elements to the expect method so that we can run the verification process against the snapshot file.

Once you execute the test, you will get the following error:

"Received value does not match stored snapshot 1."



1
Expected:
2
 - Array [
3
    <div>
4
        <input type="number” />
5
     </div>,
6
    ]
7
Actual:
8
+ Array []


The above error states that the result from  component.getElements does not match the snapshot. So we make this test pass:

1
// ComponentName.js
2
import React from 'react';
3
export default class ComponentName extends React.Component {
4
  render() {
5
    return <div><input type="number" /></div>;
6
  }
7
}


The next step is to add functionality to input by executing a function when its value changes.

We first make changes to snapshot to make the test fail:

1
//__snapshots__/ComponentName.test.js.snap
2
exports[`ComponentName should render initial layout 1`] = `
3
Array [
4
<div>
5
    <input
6
         onChange={[Function]}
7
         type="number"      
8
     />
9
</div>,
10
]
11
`;


Jest will automatically sort the props or attributes in the expect function alphabetically before verifying it against the snapshot.

After test execution, we get the following error:

1
Received value does not match stored snapshot 1.
2
Expected:
3
 - Array [
4
    <div>
5
        onChange={[Function]}
6
        <input type="number”/>
7
     </div>,
8
    ]
9
Actual:
10
+ Array [
11
    <div>
12
        <input type=”number”  />
13
     </div>,
14
    ]
Now, to make this test pass, we will add an empty function to onChange.

1
// ComponentName.js
2
import React from 'react';
3
​
4
export default class ComponentName extends React.Component {
5
  render() {
6
    return <div><input
7
      onChange={() => {}}
8
      type="number" /></div>;
9
  }
10
}


We need to make sure that the component state changes after the onChange event are dispatched. To do this, we create a new unit test which will call the onChange function by passing an event.

Then we verify that the component state contains a key named input.

1
// ComponentName.test.js
2
...
3
it("should create an entry in component state", () => {
4
    // given
5
    const component = shallow(<ComponentName />);
6
    const form = component.find('input');
7
    // when
8
    form.props().onChange({target: {
9
       name: 'myName',
10
       value: 'myValue'
11
    }});
12
    // then
13
    expect(component.state('input')).toBeDefined();
14
});
Now we get the following error:

"Expected value to be defined, instead received undefined"

So now we make the test pass by setting input in the component state

1
// ComponentName.js
2
import React from 'react';
3
​
4
export default class ComponentName extends React.Component {
5
  render() {
6
    return <div><input
7
      onChange={(event) => {this.setState({input: ''})}}
8
      type="number" /></div>;
9
  }
10
}
Now we need to make sure that the value is set in the new state. We will get this value from the event. So we create a test to make sure that the state contains this value.

1
// ComponentName.test.js
2
...
3
  it("should insert value in components state with the events value", () => {
4
    // given
5
    const component = shallow(<ComponentName />);
6
    const form = component.find('input');
7
    // when
8
    form.props().onChange({target: {
9
      name: 'myName',
10
      value: 'myValue'
11
    }});
12
    // then
13
    expect(component.state('input')).toEqual('myValue');
14
  });
15
 ~~~


Not surprisingly, we get the following error:

~~

Expected value to equal: “myValue”

Received: “”

Now we make this test pass by getting value from the event and setting it as the input value.

1
// ComponentName.js
2
import React from 'react';
3
​
4
export default class ComponentName extends React.Component {
5
  render() {
6
    return <div><input
7
      onChange={(event) => {
8
         this.setState({input: event.target.value})}}
9
      type="number" /></div>;
10
  }
11
}


Now as all the tests have passed, we can now refactor our code.

1
// ComponentName.js
2
import React from 'react';
3
​
4
export default class ComponentName extends React.Component {
5
  updateState(event) {
6
    this.setState({
7
        input: event.target.value
8
    });
9
  }
10
  render() {
11
    return <div><input
12
      onChange={this.updateState.bind(this)}
13
      type="number" /></div>;
14
  }
15
}





## ****Summary****
From the above example, it may seem that many of the steps are unnecessary and can be skipped, but to really execute Test-Driven Development in its purest form, I will suggest you to avoid skipping any step.

Using a less strict TDD process is perfectly valid as it is a very difficult technique to master but it is definitely worth doing.

TDD must be adopted by every developer as it increases your productivity and also improves the code quality, and applications developed using TDD technique are more modular and flexible.


