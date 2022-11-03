# Zigah Unit Testing Guide

## 📖 Table of contents

1. Concept of Unit Testing

- [Unit tests](#-unit-tests)
- [Design Principles](#-design-principles)
- [Importance of Unit Testing](#-importance-of-unit-testing)
- [Fakes, Mocks and Stubs](#-fakes-mocks-and-stubs)
- [Qualities of good unit test](#-qualities-of-good-unit-test)
- [Difference between test cases and test suites](#-difference-between-test-cases-and-test-suites)

2. Guidelines and Best Practices for Unit Testing

- [Know your testing framework API](#-know-your-testing-framework-api)
- [When applying TDD, always start by writing the simplest failing test](#-when-applying-tdd-always-start-by-writing-the-simplest-failing-test)
- [When applying TDD, always make baby steps in each cycle](#-when-applying-tdd-always-make-baby-steps-in-each-cycle)
- [Avoid logic in test](#-avoid-logic-in-test)
- [Name your tests properly](#-name-your-tests-properly)
- [Use the Arrange-Act-Assert pattern](#-use-the-arrange-act-assert-pattern)
- [Write minimally passing tests](#-write-minimally-passing-tests)
- [Structure your tests properly](#-structure-your-tests-properly)
- [Test the behaviour, not the internal implementation](#-test-the-behaviour-not-the-internal-implementation)
- [Don't test multiple concerns in the same test](#-dont-test-multiple-concerns-in-the-same-test-suite)
- [Don't mock everything](#-dont-mock-everything)
- [Create new tests for every defect](#-create-new-tests-for-every-defect)
- [Don't call third party APIs](#-dont-call-third-party-apis)
- [Avoid reading from disc](#-avoid-reading-from-disc)
- [Don't comment out tests](#-dont-comment-out-tests)
- [Cover the general case and the edge cases](#-cover-the-general-case-and-the-edge-cases)
- [Use dependency injection](#-use-dependency-injection)
- [Review test code first](#-review-test-code-first)
- [Tests should be maintainable](#-tests-should-be-maintainable)



## ⛩️ Concept of Unit Testing

### **Unit tests**  

Unit tests not only help us test our code, they encourage good design practices, reduce the chances of bugs reaching production, and can even serve as examples or documentation on how code functions. Properly written unit tests can also improve developer efficiency.
A unit test should test the behaviour of a unit of work: for a given input, it expects an end result.

Unit testing also is one of the most commonly misunderstood forms of testing. Unit testing refers to a very specific type of testing; a unit test should be:

- Provably reliable - should be 100% reliable so failures indicate a bug in the code.  
- Fast - should run in milliseconds, a whole unit testing suite shouldn't take longer than a couple seconds.  
- Isolated - removing all external dependencies ensures reliability and speed.

### **Design Principles**  
The key to good unit testing is to write **testable code**. Applying simple design principles can help, in particular:

- Use a **good, consistent naming convention**.
- **D**on't **R**epeat **Y**ourself: avoid code duplication.
- **Single responsibility**: each software component (function, class, component, module) should focus on a single task.
- Keep a **single level of abstraction** in the same component. For example, do not mix business logic with lower-level technical details in the same method.
- **Minimize dependencies** between components: encapsulate, interchange less information between components.
- **Support configurability** rather than hard-coding: to prevent having to replicate the exact same environment when testing.
- Apply adequate **design patterns**: especially **dependency injection**, to be able to easily substitue the component's dependencies when testing.
- **Avoid global mutable state**: to keep things easy to understand and predictable.



### **Importance of Unit Testing**
- Reduce costs by catching bugs earlier and preventing regressions.
- Increase developer confidence in changes.
- Speed up the developer inner loop.
- Act as documentation as code.


### **Fakes, Mocks and Stubs**
- ***Fake*** - A fake is a generic term that can be used to describe either a stub or a mock object. Whether it's a stub or a mock depends on the context in which it's used. So in other words, a fake can be a stub or a mock.  

- ***Mock*** - A mock object is a fake object in the system that decides whether or not a unit test has passed or failed. A mock starts out as a Fake until it's asserted against.

***Stub*** - A stub is a controllable replacement for an existing dependency (or collaborator) in the system. By using a stub, you can test your code without dealing with the dependency directly. By default, a stub starts out as a fake.


### **Qualities of good unit test**
A good unit test:  

- is not dependent on any environment; e.g. it will run on your computer and any other computer.
- does not depend on other unit tests.
- does not depend on external data: eg external API calls.
- does not have side effects.
- asserts the results of your code.
- tests a single unit of work (mostly a method).
- covers all the paths of the code you want to test.
- tests and asserts edge cases and different ranges of data.
- runs fast (< 100ms)
- is well-factored.


### **Difference between test cases and test suites**
- ***Test Case*** - A test case is developed to define the scenarios that must be validated to ensure that a system is working correctly and is built with a high level of quality. 
- ***Test Suite*** - A test suite is a collection of test cases that are grouped for test execution purposes.

• [Back to ToC](#-table-of-contents) •



## 🧭 **Guidelines and Best Practices for Unit Test**
### ✨ **Know your testing framework API**

Take time to read the API documentation of the testing framework that you have chosen to work with.

Having a good knowledge of the framework will help you in reducing the size and complexity of your test code and, in general, will help you during development.




<!-- The goal of these guidelines is to make your tests:

- **Readable**
- **Maintainable**
- **Trustworthy**

These are the 3 pillars of good unit testing.

All the following examples assume the usage of the [Jest testing framework](https://jestjs.io/).

• [Back to ToC](#-table-of-contents) •

### ✨ Whenever possible, use TDD

**Test-Driven Development is a design process, not a testing process.** It's a highly-iterative process in which you design, test, and code more or less at the same time. It goes like this:

1. **Think:** Figure out what test will best move your code towards completion. (Take as much time as you need. This is the hardest step for beginners.)
2. **Red:** Write a very small amount of test code. Only a few lines... Run the tests and watch the new test fail: the test bar should turn red.
3. **Green:** Write a very small amount of production code. Again, usually no more than a few lines of code. Don't worry about design purity or conceptual elegance. Sometimes you can just hardcode the answer. This is okay because you'll be refactoring in a moment. Run the tests and watch them pass: the test bar will turn green.
4. **Refactor:** Now that your tests are passing, you can make changes without worrying about breaking anything. Pause for a moment, look at the code you've written, and ask yourself if you can improve it. Look for duplication and other "code smells." If you see something that doesn't look right, but you're not sure how to fix it, that's okay. Take a look at it again after you've gone through the cycle a few more times. (Take as much time as you need on this step.) After each little refactoring, run the tests and make sure they still pass.
5. **Repeat:** Do it again. You'll repeat this cycle dozens of times in an hour. Typically, you'll run through several cycles (three to five) very quickly, then find yourself slowing down and spending more time on refactoring. Then you'll speed up again.

This process works well for two reasons:

1. You're working in baby steps, constantly forming hypotheses and checking them. Whenever you make a mistake, you catch it right away. It's only been a few lines of code since you made the mistake, which makes the mistake very easy to find and fix. We all know that finding mistakes, not fixing them, is the most expensive part of programming.
2. You're always thinking about design. Either you're deciding which test you're going to write next, which is an interface design process, or you're deciding how to refactor, which is a code design process. All of this thought on design is immediately tested by turning it into code, which very quickly shows you if the design is good or bad.

Notice also how code written without a test-first approach is often very hard to test! -->

• [Back to ToC](#-table-of-contents) •

### ✨ When applying TDD, always start by writing the simplest failing test

**:(**

```js
it("should properly calculate a sum of 2 numbers", () => {
  const result = sumFigures(1, 5);
  expect(result).toBe(6);
});
```

**:)**

```js
it("should return null when the expression has no arguments", () => {
  const result = sumFigures();
  expect(result).toBeNull();
});
```

From there, start building the functionalities incrementally.

• [Back to ToC](#-table-of-contents) •



### ✨ **When applying TDD, always make baby steps in each cycle**

Build your tests suite from the simple case to the more complex ones. Keep in mind the incremental design. Deliver new code fast, incrementally, and in short iterations:

**:(**

```js
it("should return null when the expression has no arguments", () => {
  const result = sumFigures();
  expect(result).toBeNull();
});

it("should properly calculate a sumFIgures expression", () => {
  const result = sumFIgures(10, 5, 4);
  expect(result).toBe(19);
});
```

**:)**

```js
describe("The sumFIgures expression evaluator", () => {
  it("should return null when the expression has no arguments", () => {
    const result = sumFigures();
    expect(result).toBeNull();
  });

  it("should return the same value when the expression holds a single value", () => {
    const result = sumFIgures(42);
    expect(result).toBe(42);
  });

  describe("Additions", () => {
    it("should properly calculate a simple addition", () => {
      const result = sumFigures(24, 10);
      expect(result).toBe(34);
    });


    it("should properly calculate a complex addition", () => {
      const result = sumFigures(5, 10, 15, 20);
      expect(result).toBe(50);
    });
  });

});
```

• [Back to ToC](#-table-of-contents) •


### ✨ **Avoid logic in your tests**

Always use simple statements. Don't use loops and/or conditionals. If you do, you add a possible entry point for bugs in the test itself:

- Conditionals: you don't know which path the test will take.
- Loops: you could be sharing state between tests.

• [Back to ToC](#-table-of-contents) •



### ✨ **Name your tests properly**
Tests names should be concise, explicit, descriptive and in correct English. Read the output of the test runner and verify that it is understandable!

Keep in mind that someone else will read it too and that tests can be the live documentation of the code:

**:(**

```js
describe("myGallery", () => {
  it("init set correct property when called (thumb size, thumbs count)", () => {});
});
```

**:)**

```js
describe("The Gallery instance", () => {
  it("should properly calculate the thumb size when initialized", () => {});

  it("should properly calculate the thumbs count when initialized", () => {});
});
```

In order to help you write test names properly, you can use the **"unit of work - scenario/context - expected behaviour"** pattern:

```js
describe("[unit of work]", () => {
  it("should [expected behaviour] when [scenario/context]", () => {});
});
```

Or if there are many tests that follow the same scenario or are related to the same context:

```js
describe("[unit of work]", () => {
  describe("when [scenario/context]", () => {
    it("should [expected behaviour]", () => {});
  });
});
```

For example:

**:) :)**

```js
describe("The Gallery instance", () => {
  describe("when initialized", () => {
    it("should properly calculate the thumb size", () => {});

    it("should properly calculate the thumbs count", () => {});
    
  });
});
```

You might also want to use this pattern to describe a class and its methods:

```js
describe("Gallery", () => {
  describe("init()", () => {
    it("should properly calculate the thumb size", () => {});

    it("should properly calculate the thumbs count", () => {});
  });

  describe("goTo(index)", () => {});

});
```

• [Back to ToC](#-table-of-contents) •


### ✨ **Use the Arrange-Act-Assert pattern**

This pattern is a good support to help you read and understand tests more easily:

- The **arrange** part is where you set up the objects to be tested: initializing input variables, setting up spies, etc.
- The **act** part is where you act upon the code under test: calling a function or a class method, storing the result, ...
- The **assert** part is where you test your expectations.

```js
describe("Addition", () => {
  describe("Add simple strings", () => {
    it("should sum set of strings", () => {
      // Arrange
    const stringCalculator = new StringCalculator();

    // Act
    const actual = stringCalculator.add('123456');

    // Assert
    expect(actual).toEqual("21")

    });
  });
});
```

This pattern is also named "Given-When-Then" or "Setup-Exercise-Verify".

• [Back to ToC](#-table-of-contents) •


### ✨ **Write minimally passing tests**
The input to be used in a unit test should be the simplest possible in order to verify the behavior that you're currently testing.  
Tests that include more information than required to pass the test have a higher chance of introducing errors into the test and can make the intent of the test less clear. When writing tests, you want to focus on the behavior. Setting extra properties on models or using non-zero values when not required, only detracts from what you are trying to prove.

```js
describe("Addition", () => {
  describe("Add simple strings", () => {
    it("should sum set of strings", () => {
      // Arrange
    const stringCalculator = new StringCalculator();

    // Act
    const actual = stringCalculator.add('0');

    // Assert
    expect(actual).toEqual('0')

    });
  });
});
```

• [Back to ToC](#-table-of-contents) •

### ✨ **Structure your tests properly**

Don't hesitate to nest your suites to structure logically your tests in subsets:

**:(**

```js
describe("A set of functionalities", () => {
  it("a set of functionalities should do something nice", () => {});

  it("a subset of functionalities should do something great", () => {});

  it("a subset of functionalities should do something awesome", () => {});

  it("another subset of functionalities should also do something great", () => {});
});
```

**:)**

```js
describe("A set of functionalities", () => {
  it("should do something nice", () => {});

  describe("A subset of functionalities", () => {
    it("should do something great", () => {});

    it("should do something awesome", () => {});
  });

  describe("Another subset of functionalities", () => {
    it("should also do something great", () => {});
  });
});
```

• [Back to ToC](#-table-of-contents) •






Don't hesitate to nest your suites to structure logically your tests in subsets:

**:(**

```js
describe("A set of functionalities", () => {
  it("a set of functionalities should do something nice", () => {});

  it("a subset of functionalities should do something great", () => {});

  it("a subset of functionalities should do something awesome", () => {});

  it("another subset of functionalities should also do something great", () => {});
});
```

**:)**

```js
describe("A set of functionalities", () => {
  it("should do something nice", () => {});

  describe("A subset of functionalities", () => {
    it("should do something great", () => {});

    it("should do something awesome", () => {});
  });

  describe("Another subset of functionalities", () => {
    it("should also do something great", () => {});
  });
});
```

• [Back to ToC](#-table-of-contents) •

### ✨ **Test the behaviour, not the internal implementation**

**:(**

```js
it("should add a user in memory", () => {
  userManager.addUser("Dr. Falker", "Joshua");

  expect(userManager._users[0].name).toBe("Dr. Falker");
  expect(userManager._users[0].password).toBe("Joshua");
});
```

A better approach is to test at the same level of the API:

**:)**

```js
it("should add a user in memory", () => {
  userManager.addUser("Dr. Falker", "Joshua");

  expect(userManager.loginUser("Dr. Falker", "Joshua")).toBe(true);
});
```

- Pro: changing the internal implementation will not necessarily force you to refactor the tests.
- Con: when a test is failing, you might have to debug to know which part of the code needs to be fixed.

Here, a balance has to be found, unit-testing some key parts can be beneficial.

• [Back to ToC](#-table-of-contents) •

### ✨ **Don't test multiple concerns in the same test**

If a method has several end results, each one should be tested separately so that whenever a bug occurs, it will help you locate the source of the problem directly:

**:(**

```js
it("should send the profile data to the API and update the profile view properly", () => {
  expect(...)to(...);
  expect(...)to(...);
});
```

**:)**

```js
it("should send the profile data to the API", () => {
    expect(...)to(...);
});

it("should update the profile view properly", () => {
    expect(...)to(...);
});
```

• [Back to ToC](#-table-of-contents) •

### ✨ **Don't mock everything**

The idea to keep in mind is that **dependencies can still be real objects**. Don't mock everything because you can. Consider using the real version if:

- it does not create a shared state between the tests, causing unexpected side effects,
- the code being tested does not make HTTP requests or browser page reloads,
- the speed of execution of the tests stays within the limits you fixed,
- it leads to a simple, nice and easy tests setup.

• [Back to ToC](#-table-of-contents) •


### ✨ **Create new tests for every defect**
Whenever a bug is found, create a test that replicates the problem **before touching any code**. Then fix it.

• [Back to ToC](#-table-of-contents) •


### ✨ **Don't call third party APIs**
If your test cases depend on a third party API: eg an AXIOS or HTTP request, **do not** make a HTTP/API request to the server; always mock the server response and test your implementation from there.

• [Back to ToC](#-table-of-contents) •

### ✨ **Avoid reading from disc**
If your test cases needs to read from an IN-MEMEORY storage, **do not** try to read from the disc, instead, replicate/mock the sample response.

• [Back to ToC](#-table-of-contents) •

### ✨ **Don't comment out tests**

Never. Ever. Tests have a reason to be or not.

Don't comment them out because they are too slow, too complex or produce false negatives. Instead, make them fast, simple and trustworthy. If not, remove them completely.

• [Back to ToC](#-table-of-contents) •

### ✨ **Cover the general case and the edge cases**

Having edge cases covered will:

- clarify what the code does in a wide range of situations,
- capture regressions early when the code is refactored,
- help the future reader fully understand what the code fully does, as tests can be the live documentation of the code.

**:(**

```js
it("should properly calculate a sumOfStrings expression", () => {
  const result = sumOfStrings("5 1 2 + 4 * - 10 /");
  expect(result).toBe(-0.7);
});
```

**:)**

```js
describe("The sumOfStrings expression evaluator", () => {
  it("should return null when the expression is an empty string", () => {
    const result = sumOfStrings("");
    expect(result).toBeNull();
  });

  it("should return the same value when the expression holds a single value", () => {
    const result = sumOfStrings("42");
    expect(result).toBe(42);
  });

  it("should properly calculate an expression", () => {
    const result = sumOfStrings("5 1 2 + 4 * - 10 /");
    expect(result).toBe(-0.7);
  });

  it("should throw an error whenever an invalid expression is passed", () => {
    const compute = () => sumOfStrings("1 + - 1");
    expect(compute).toThrow();
  });
});
```

• [Back to ToC](#-table-of-contents) •

### ✨ **Use dependency injection**

**:(**

```js
describe("when the user has already visited the page", () => {
  // storage.getItem('page-visited', '1') === '1'
  describe("when the survey is not disabled", () => {
    // storage.getItem('survey-disabled') === null
    it("should display the survey", () => {
      const storage = window.localStorage;
      storage.setItem("page-visited", "1");
      storage.setItem("survey-disabled", null);

      const surveyManager = new SurveyManager();
      jest.spyOn(surveyManager, "display");

      surveyManager.start();

      expect(surveyManager.display).toHaveBeenCalled();
    });
  });
});
```

We created a permanent storage of data. What happens if we do not properly clean it between tests? We might affect the result of other tests. By using dependency injection, we can prevent this behaviour:

**:)**

```js
describe("when the user has already visited the page", () => {
  // storage.getItem('page-visited', '1') === '1'
  describe("when the survey is not disabled", () => {
    // storage.getItem('survey-disabled') === null
    it("should display the survey", () => {
      // E.g. https://github.com/tatsuyaoiw/webstorage
      const storage = new MemoryStorage();
      storage.setItem("page-visited", "1");
      storage.setItem("survey-disabled", null);

      const surveyManager = new SurveyManager(storage);
      jest.spyOn(surveyManager, "display");

      surveyManager.start();

      expect(surveyManager.display).toHaveBeenCalled();
    });
  });
});
```

• [Back to ToC](#-table-of-contents) •

### ✨ **Review test code first**

[When reviewing code](https://github.com/mawrkus/pull-request-review-guide), always start by reading the code of the tests. Tests are mini use cases of the code that you can drill into.

It will help you understand the intent of the developer very quickly (could be just by looking at the names of the tests).

• [Back to ToC](#-table-of-contents) •

### ✨ **Tests should be maintainable**
A maintainable test should: 
- be isolated from each other and repeatable.
- enusre that testing private or protected methods is not the norm (public is always better).
- ensure tests are not over-specified.
- ensure that state-based testing is preferred over using interaction testing.
- ensure that strict mocks are used as little as possible (leads to over specification and fragile tests)
- enusure that there is no more than one mock per test.
- ensure that tests do not mix mocks and regular asserts in the same test (testing multiple things) 
- ensure that tests ‘verify’ mock calls only on the single mock object in the test, and not on all the fake objects in the tests (the rest are stubs, this leads to over specification and fragile tests).
- make sure the test verifies only on a single call to a mock object. Verifying multiple calls on a mock object is either over specification or testing multiple things.
- make sure that only in very rare cases a mock is also used as a stub to return a value in the same test.

• [Back to ToC](#-table-of-contents) •



### Tools

- Jest: https://jestjs.io/

