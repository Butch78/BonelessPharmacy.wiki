## Rationale for VSTest

The backend of Boneless Pharmacy heavily utilizes the VSTest Unit Testing
framework for all aspects of Unit Testing as it is the default Unit Testing
framework for Visual Studio, meaning it's very easy to get up and testing.

The only real drawback of VSTest is that you _will need_ to use Visual Studio at 
this time for checking the code coverage of the tests (until I can find a good
automation system).

## Running Tests

Tests can be executed in three ways:

1. Visual Studio's built in test runner
    - Is nice because it's UI Based
    - Kind of bulky tho
    - Will allow for you to check code coverage
2. Using the C# Extension for VSCode (Possibly Atom?)
    - With newer updates the OmniSharp Extension has Unit Testing support
    - Is a mix of UI and CLI, you can click specific tests and run them to debug them
    - Really simple yet lightweight solution
3. Using the CLI
    - Just run `dotnet test` in the `backend-tests` directory
    - Fastest and ugliest method

## Creating Tests

There are test generators, they don't work amazingly so just copy and past the `UnitTest1.cs` class and follow the structure accordingly.