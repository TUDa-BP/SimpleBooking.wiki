Tests were primarily done by manual testing since the scope of the project did not allow to do excessive unit tests. Nevertheless testing also took place via unit tests if it was possible.

## Unit Testing
Unit tests were conducted to ensure the project functions independently of the Appwrite instance. These tests help verify core functionality without relying on external dependencies. The primary focus of unit testing was on rendering components correctly. By isolating individual elements, the tests ensured that UI components behave as expected. This approach enhances reliability and simplifies debugging by detecting issues early in development.

To run unit tests enter the following line in your shell:
```shell
npm run test:unit
```

## Manual Testing

Manual testing was performed to validate the project's functionality in "real" usage scenarios. This process involved interacting with the application as an end user of each role (`admin`,`phd`, `student`) to identify potential issues that automated tests might miss. Key aspects of manual testing included verifying user interactions, checking data consistency, and ensuring smooth navigation. Special attention was given to edge cases, such as incorrect user inputs and system limitations. By conducting thorough manual tests, we ensured a reliable and user-friendly experience before deployment.\
Testing the full website was not feasible since the project's scope required using a free Appwrite instance, which allowed only five cloud functions at a time.