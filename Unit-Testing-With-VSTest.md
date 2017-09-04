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

## Data Testing Method #1 : DataRows

```csharp
[DataTestMethod]
[DataRow("mg")]
[DataRow("capsules")]
[DataRow("days")]
public void TestMeasurementHasSuffix(string suffix)
{
    Measurement testMeasurement = new Measurement();
    testMeasurement.Suffix = suffix;
    Assert.AreEqual(suffix, testMeasurement.Suffix);
}
```

Assigning the `[DataTestMethod]` attribute to a unit test will allow you to pass in multiple sets of parameters to the test method.
This is much nicer than manually writing up something like a for-loop inside the test as it ensures the tests are encapsulated from
each other and so the validity of the tests is upheld. Think of the tuple provided in `DataRow` as being substituted into the paramaters
of the method and it'll be easy to work with.

## Data Testing Method #2 : Faker

The solution includes `Bogus` as a dependency as it is amazing for defining 
model generators based on viable fake data. To use `Bogus` just add a `Faker`
class to your `TestClass`'s members, ensuring you initialize it with a defined
`TestInitializer`. This method is good for times where data can be random and
there may be benefits to using data you haven't explicitly written up.

Note the reference for what kind of data `Bogus` provides is on the [project's 
Github page](https://github.com/bchavez/Bogus/) (I think it's pretty solid).

```csharp
[TestClass]
    public class SalesItemTests
    {
        private Faker _gen;

        /// <summary>
        /// The SetUp code for each test
        /// </summary>
        /// <remarks>
        /// Creating a new Faker instance every test is a good way to assure the data
        /// being generated is unique every time (despite it possibly not making a great)
        /// difference
        /// </remarks>
        [TestInitialize]
        public void SetUp()
        {
            _gen = new Faker();
        }

        /// <summary>
        /// Ensure that a SaleItem has a Name property
        /// </summary>
        [TestMethod]
        public void AssertSalesItemHasName()
        {
            SalesItem testItem = new SalesItem(); 
            // Generating fake data is as easy as calling functions on a subclass
            string productName = _gen.Commerce.ProductName();
            testItem.Name = productName;
            Assert.AreEqual(productName, testItem.Name);
        }
...
```