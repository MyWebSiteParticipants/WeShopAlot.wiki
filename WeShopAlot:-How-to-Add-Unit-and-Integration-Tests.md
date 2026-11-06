Nov 6, 2026 · @Mohaymin

The short version

WeShopAlot already has a working test setup: you add tests to two existing projects, `WeShopAlot.Testing.Unit` and `WeShopAlot.Testing.WebApis`, plus `.spec.ts` files in the Angular client. You do not need to create new projects or install new tools.
A test is a small method that runs a piece of the app and checks the result. If someone later breaks that behavior, the test fails before the change is merged. CI runs the tests on every pull request (see docs/BuildGate.md).
The project uses four kinds of tests, from fastest to slowest:




| Tier     | Where         | What it runs       | Needs        | Runs in CI |
| -------- | ------------- | ------------------ | ------------ | ---------- |
| Unit     | `WeShopAlot.Testing.Unit`|	One class or method, no I/O|	.NET SDK only| Yes|
|API, in-memory|`WeShopAlot.Testing.WebApis` (`ApiTests`)|The whole API over HTTP, in-memory database, fake Redis|.NET SDK only|Yes|
|API, SQL Server|`WeShopAlot.Testing.WebApis` (`SqlApiTests`)|The whole API against a real, throw-away LocalDB database|LocalDB	| Not yet (story #31)|
|Angular| `Solution/Client/src/**/*.spec.ts` | Client services and components, HTTP faked | Node.js	| Yes |

The rule of thumb: write the fastest test that can catch the bug. Most new tests should be unit tests.

### The test projects in `Solution`
Use the first two projects for all new .NET tests. The others are leftovers that story 7 in docs/Sprint3-Testing-Stories.md will delete or fill in.
|Project | Status | What lives there |
| ------ | ------ | ---------------- |
| `WeShopAlot.Testing.Unit` | Use it | Specifications, mapping, models, seed data. Folders mirror the code: `Specifications/`, `Mapping/`, `Models/`, `Seed/`. |
|`WeShopAlot.Testing.WebApis` |Use it | `ApiTests` + `WeShopAlotApiFactory` (in-memory), `SqlApiTests` + `WeShopAlotSqlApiFactory` (SQL Server), shared fakes in `TestDoubles.cs`. |
| `WeShopAlot.Testing.Services` | Placeholder | One empty `TestMethod1`. |
|`WeShopAlot.Testing.Repositories` | Placeholder | One empty test, old `OurGov` namespace. |
| `WeShopAlot.Testing.XSLT` | Placeholder | One empty test. |
| `WeShopAlot.Testing.Shared` | Old sketch | Base classes replaced by the factories above. |

All .NET test projects use MSTest (`[TestClass]`, `[TestMethod]`, `Assert`). There is no mocking library; when code needs a dependency, write a small fake class by hand, as `TestDoubles.cs` does for Redis.

### Running the tests
Run everything from the `Solution` folder. The commands work in PowerShell on Windows and in a terminal on Mac or Linux.
```powershell
cd C:\Projects\WeShopAlot\Solution

dotnet test                                          # every .NET test (SQL tier only if LocalDB is installed)
dotnet test WeShopAlot.Testing.Unit                  # unit tests only, a few seconds
dotnet test WeShopAlot.Testing.WebApis --filter "TestCategory!=SqlServer"   # what CI runs
dotnet test WeShopAlot.Testing.WebApis --filter TestCategory=SqlServer      # SQL Server tier only
dotnet test --filter "FullyQualifiedName~TokenServiceTests"                # one class while you work on it

cd Client
npx ng test --watch=false                            # Angular tests, once
npx ng test                                          # Angular tests, re-run on every save
```
In Visual Studio, open `WeShopAlot.sln` and choose Test > Test Explorer. Click Run All, or right-click a single test and choose Debug to stop at a breakpoint inside it. In VS Code, the C# Dev Kit extension adds the same Testing panel.
A test result is one of three things: Passed, Failed (the message says which `Assert` broke and why), or Inconclusive/Skipped. The SQL Server tests report Inconclusive, not Failed, on a machine without LocalDB.

### What a test looks like
Every test follows Arrange, Act, Assert: set up the inputs, call the code once, check the result. This one is from `ProductSpecParamsTests.cs`:
```csharp
[TestClass]                                   // a class that holds tests
public class ProductSpecParamsTests
{
    [TestMethod]                              // one test
    public void PageSize_AboveFifty_IsCappedAtFifty()
    {
        var p = new ProductSpecParams();      // Arrange

        p.PageSize = 500;                     // Act

        Assert.AreEqual(50, p.PageSize,       // Assert: expected first, then actual
            "a client cannot ask for the whole catalog in one page");
    }
}
```
Conventions used across the repo:
* Name = `Thing_Situation_ExpectedResult`, so a failing test explains itself: `NewOrder_StartsPending`, `Login_WrongPassword_Returns401`.
* One behavior per test. Several `Assert` lines are fine when they check the same behavior.
* Add a message to an `Assert` when the reason isn't obvious; it is printed when the test fails.
* No order dependence. Tests run in any order. Each one creates its own data (its own user email, its own basket id).
* Test the bug you fixed. Write the test first, watch it fail, then fix the code. `Search_Null_IsAllowed` is an example.
The asserts you will use most:
Assert	Checks
`Assert.AreEqual(expected, actual)`	Two values are equal
`Assert.IsTrue(condition)` / `IsFalse`	A condition holds
`Assert.IsNull(value)` / `IsNotNull`	A value is (not) null
`CollectionAssert.AreEqual(expected, actual)`	Two lists match, in order
`StringAssert.Contains(text, part)`	Text contains a substring
`Assert.ThrowsExactly<T>(() => ...)`	Code throws exception type `T`
For code that runs once per class, MSTest has `[ClassInitialize]` and `[ClassCleanup]`; for code before every test, `[TestInitialize]`. `ApiTests` uses `ClassInitialize` to start the API once for all its tests.

### Adding a unit test, step by step
A unit test belongs in `WeShopAlot.Testing.Unit` when the code can be called with `new` and plain values: no HTTP, no database, no Redis. This example covers story 4, `TokenService`, which only needs configuration values.
* Create a branch from `dev`, named as the story says: `git checkout -b test/token-service`.
* Add a file in the folder that mirrors the code. `TokenService` lives in `WeShopAlot.Infrastructure.Services`, so create `WeShopAlot.Testing.Unit/Services/TokenServiceTests.cs`.
* Write the test class. `[TestClass]` and `[TestMethod]` need no `using`; `Usings.cs` already imports MSTest for the whole project.
```csharp
   using System.IdentityModel.Tokens.Jwt;
   using Microsoft.Extensions.Configuration;
   using WeShopAlot.Data.Models;
   using WeShopAlot.Infrastructure.Services;
   
   namespace WeShopAlot.Testing.Unit.Services
   {
       [TestClass]
       public class TokenServiceTests
       {
           private const string Issuer = "https://weshopalot.test";
   
          // Real configuration, built in memory: no user secrets needed.
           private static TokenService CreateService() =>
               new TokenService(new ConfigurationBuilder()
                   .AddInMemoryCollection(new Dictionary<string, string>
            {
                       ["Token:Key"] = new string('k', 64),   // HS512 needs 64+ bytes
                       ["Token:Issuer"] = Issuer
                   })
                   .Build());
   
           private static AppUser Ada() => new() { DisplayName = "Ada", EmailAddress = "ada@test.com" };
   
           [TestMethod]
           public void CreateToken_CarriesTheConfiguredIssuer()
           {
               var service = CreateService();
   
               var token = new JwtSecurityTokenHandler().ReadJwtToken(service.CreateToken(Ada()));
   
               Assert.AreEqual(Issuer, token.Issuer, "the API rejects tokens without its issuer");
           }
   
           [TestMethod]
           public void CreateToken_ContainsTheUsersEmail()
           {
               var token = new JwtSecurityTokenHandler().ReadJwtToken(CreateService().CreateToken(Ada()));
   
               Assert.IsTrue(token.Claims.Any(c => c.Value == "ada@test.com"));
           }
   
           [TestMethod]
           public void CreateToken_ExpiresInAboutOneDay()
           {
               var token = new JwtSecurityTokenHandler().ReadJwtToken(CreateService().CreateToken(Ada()));
   
               var hoursLeft = (token.ValidTo - DateTime.UtcNow).TotalHours;
               Assert.IsTrue(hoursLeft > 23 && hoursLeft <= 24, $"expires in {hoursLeft:F1} hours");
           }
       }
   }
```
* Run it: `dotnet test WeShopAlot.Testing.Unit`. All tests should pass.
* Prove it can fail. Change the expected issuer to a wrong value, run again, see red, then change it back. A test that never fails catches nothing.
* Commit and open a pull request into `dev`.

If the class you want to test has dependencies (an `IUnitOfWork`, an `IBasketRepository`), you have two options:
* Preferred: move the logic you care about into a plain static method that takes values, and test that. Story 5 does this for order pricing.
* Otherwise: write a small fake class that implements the interface, like `InMemoryBasketRepository` in `TestDoubles.cs`, and pass it to the constructor. If the test then needs most of the app wired up, it is an API test instead (next section).

If a `using` doesn't resolve, the unit project may be missing a reference. It already references `WeShopAlot.Data` and the Web API project, which bring in most other projects.

### Adding an API integration test (in-memory)
An integration test checks that several parts work together. Here that means sending a real HTTP request to the whole API (routing, controllers, authentication, AutoMapper, error middleware) and checking the response. Add it to `ApiTests.cs` in `WeShopAlot.Testing.WebApis`.

You don't start anything yourself. `WeShopAlotApiFactory` runs the API inside the test process with:
* an in-memory database seeded by `SeedAsync()` with 2 brands, 2 types, 3 products and 2 delivery methods;
* fake Redis (`NoResponseCache`, `InMemoryBasketRepository` from `TestDoubles.cs`);
* test settings for `Token:Key` and the connection strings, so no user secrets are needed.
`ClassInitialize` in `ApiTests` creates the factory once and gives every test a ready `client`. So a new test is just a new method:
```csharp
[TestMethod]
public async Task Products_NoSort_ComeBackInNameOrder()
{
    // Act: a real GET against the in-memory API
    var page = await ReadAsync(await client.GetAsync("/api/product"));

    // Assert on the JSON the browser would receive
    var names = page.GetProperty("data").EnumerateArray()
        .Select(p => p.GetProperty("name").GetString()).ToArray();
    CollectionAssert.AreEqual(
        new[] { "Angular Speedster Board", "Core Purple Hat", "Green Angular Board" }, names);
}
```
For an endpoint that needs a signed-in user, use the helper that registers a fresh user and returns a token. Give every test its own email address so tests don't collide:
```csharp
[TestMethod]
public async Task Orders_NewUser_HasNoOrders()
{
    var token = await RegisterAsync("no-orders@test.com");

    using var request = new HttpRequestMessage(HttpMethod.Get, "/api/order");
    request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", token);
    var response = await client.SendAsync(request);

    Assert.AreEqual(HttpStatusCode.OK, response.StatusCode);
    Assert.AreEqual(0, (await ReadAsync(response)).GetArrayLength());
}
```
Helpers already in `ApiTests`: `RegisterAsync(email)` returns a token; `ReadAsync(response)` parses the body as JSON. `client.GetFromJsonAsync<ProductToReturnDto>(url, Json)` reads straight into a DTO.

What to check in these tests: status codes (200, 400, 401, 404), response shape and field names, sign-in and authorization, and rules that run on the server (like `Checkout_BasketToOrder_UsesServerPrices`). What they cannot catch: foreign keys, column lengths, migrations and real SQL behavior, because the in-memory database ignores them. Those belong in the SQL Server tier.

### Adding an API integration test (SQL Server)
Use this tier only for questions a real database answers: did the migrations apply, do foreign keys and column sizes hold, does SQL sort and page correctly, is the shipped catalog loaded. Add the test to `SqlApiTests.cs`.

`WeShopAlotSqlApiFactory` creates a fresh database on LocalDB for each test class (named like `WeShopAlotTests_20261106_101500_…`), applies the migrations, loads the real seed data (16 products, 10 brands, 7 types, 4 delivery methods) and drops the database at the end. Your own `WeShopAlot` database is never touched, and you don't need to set any secrets.
```csharp
[TestMethod]
public async Task Search_IsCaseInsensitive_OnSqlServer()
{
    var page = await ReadAsync(await client.GetAsync("/api/product?search=BLONDIE"));

    var names = page.GetProperty("data").EnumerateArray()
        .Select(p => p.GetProperty("name").GetString()).ToList();
    CollectionAssert.Contains(names, "Blondie");
}
```
To look past HTTP at the rows themselves, open a context on the test database:
```csharp
await using var db = factory.CreateDbContext();
var order = await db.Orders.SingleAsync(o => o.BuyerEmail == "me@sql.test");
```
Three habits from docs/Database.md, section 4:
* Take expected values from the seed files, not typed numbers: `SeedData.Load().Products.Count`.
* Look up ids by name with `ProductIdAsync("Blondie")`; identity values are not guaranteed.
* Keep each test self-contained: register your own user and don't rely on another test running first.
A new test class in this tier must copy three things from `SqlApiTests`: the `[TestCategory("SqlServer")]` attribute (CI filters on it), the `ClassInitialize` that calls `TryRecreateAndSeedAsync()`, and the `[TestInitialize]` that marks tests Inconclusive when no SQL Server is available.
### Adding an Angular test (Vitest)
The client's tests run on Vitest through `ng test`. A test file sits next to the code it tests and ends in `.spec.ts`; Angular finds it automatically. Existing examples: `shop/shop.service.spec.ts`, `basket/basket.service.spec.ts`, `checkout/checkout.service.spec.ts`.

A pure function needs nothing but `describe`, `it` and `expect`. This is the easiest kind of test and the one story 6 asks for:
```ts
// src/app/shared/models/basket-totals.spec.ts
import { calculateTotals } from './basket-totals';

describe('calculateTotals', () => {
  it('multiplies price by quantity and adds shipping', () => {
    const basket = { id: 'b1', shippingPrice: 5,
      items: [{ id: 1, productName: 'Hat', price: 10, quantity: 2, pictureUrl: '', brand: 'B', type: 'T' }] };

    expect(calculateTotals(basket)).toEqual({ shipping: 5, subtotal: 20, total: 25 });
  });
});
```
A service that calls the API uses Angular's `TestBed` with a fake HTTP backend. No server runs; the test checks the request and hands back a response with `flush`:
```ts
beforeEach(() => {
  TestBed.configureTestingModule({ providers: [provideHttpClient(), provideHttpClientTesting()] });
  service = TestBed.inject(ShopService);
  http = TestBed.inject(HttpTestingController);
});
afterEach(() => http.verify());           // fails if a request was not expected

it('asks for the brands', () => {
  service.getBrands().subscribe();
  const req = http.expectOne(environment.apiUrl + 'product/brands');
  expect(req.request.method).toBe('GET');
  req.flush([]);
});
```
Copy the setup from `shop.service.spec.ts` and change the service and URLs for the one you are testing.

Run with `npx ng test --watch=false` in `Solution/Client`. If `npm ci` has never been run on your machine, run `npm install` first.

### Where does my test go?
[embedded content: where a new test goes, 3 questions, 4 places]
If you are unsure, start with a unit test. When it would need a fake for half the app, move it up one tier.

### Before you open a pull request

[ ] The new test fails without your change (or with the bug put back) and passes with it.

[ ] Its name says what it checks: `Thing_Situation_ExpectedResult`.

[ ] It creates its own data and passes when run alone and with the rest.

[ ] `dotnet test WeShopAlot.Testing.Unit` and `dotnet test WeShopAlot.Testing.WebApis` are green locally.

[ ] For client changes, `npx ng test --watch=false` is green.

[ ] No secrets in the test: use made-up values like `new string('k', 64)`, never a real `sk_test_` key.

CI runs the unit tests, the in-memory API tests and the Angular tests on every pull request. The SQL Server tier runs only on your machine until story #31 adds it to CI.

### When something goes wrong
Symptom	Likely cause and fix
Test doesn't show up in Test Explorer	Missing `[TestClass]` or `[TestMethod]`, or the class isn't `public`. Rebuild.
`The file '...WeShopAlot.Testing.Unit' does not exist`	You're not in the `Solution` folder. `cd C:\Projects\WeShopAlot\Solution` first.
SQL Server tests are all Inconclusive	LocalDB isn't running. `sqllocaldb start MSSQLLocalDB`, then re-run.
Passes locally, fails in CI	Linux is case-sensitive: `WeShopAlot..WebAPI` must be spelled exactly. Or a file isn't committed: check `git status`.
Passes alone, fails with the others	It depends on data another test created. Use a unique email or basket id.
`async` test passes but checks nothing	The method returns `void`. Async tests must return `Task`.
More detail: docs/BuildGate.md for CI, docs/Database.md section 4 for the SQL tier, and docs/Sprint3-Testing-Stories.md for ready-made tasks to practise on.