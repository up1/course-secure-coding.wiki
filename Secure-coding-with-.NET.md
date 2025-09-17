# Secure coding with .NET 8 C# 
* [Reference project](https://github.com/up1/course-secure-coding/tree/main/workshop/demo-secure-code)

## 1. Insecure code with .NET 8 C#
* REST API

### 1.1 List of issues from code
```
[ApiController]
[Route("api/insecure/orders")]
public class InsecureCheckoutController : ControllerBase
{
    // A fake database for demonstration
    private static readonly List<Order> _orders = new List<Order>();
    private static int _nextOrderId = 1;

    // FLAW 1: Taking a complex object directly and trusting its properties.
    // FLAW 2: The user can specify their own UserId.
    // FLAW 3: No authentication or authorization is required to create an order.
    [HttpPost]
    public IActionResult CreateOrder([FromBody] Order order)
    {
        try
        {
            // The user can set any TotalAmount, Status, or even the CreatedAt timestamp.
            // There's no server-side validation of the order total.
            order.Id = _nextOrderId++;
            _orders.Add(order);

            // Returns the entire sensitive order object.
            return Ok(order);
        }
        catch (Exception ex)
        {
            // FLAW 4: Leaking internal server information in error messages.
            return StatusCode(500, $"An internal error occurred: {ex.Message}");
        }
    }

    // FLAW 5: Anyone can retrieve any order by guessing the ID.
    // FLAW 6: No authentication check.
    [HttpGet("{id}")]
    public IActionResult GetOrder(int id)
    {
        var order = _orders.FirstOrDefault(o => o.Id == id);
        if (order == null)
        {
            return NotFound();
        }
        return Ok(order); // Returns the order, even if it belongs to another user.
    }
}
```

### 1.2 Problems from OWASP API Top 10

API1:2023 - Broken Object Level Authorization (BOLA)
``` The GetOrder(int id) endpoint allows any user to retrieve any order just by knowing its ID. 
There's no check to see if the person requesting the order is the one who owns it. 
An attacker could iterate through IDs (/api/insecure/orders/1, /api/insecure/orders/2, etc.) to steal everyone's order history.
```

API2:2023 - Broken Authentication
```
The endpoints are completely public. 
Anyone can create or view orders without proving their identity.
```

API3:2023 - Broken Object Property Level Authorization (BOPLA) / Mass Assignment
```
The CreateOrder endpoint accepts the entire Order object. 
A malicious user could craft a JSON payload to set properties they shouldn't control.

{
  "userId": 1,
  "orderItems": [{"productId": 1, "quantity": 1, "pricePerItem": 100}],
  "totalAmount": 0.01,  // They set their own price!
  "status": "Shipped", // They mark it as shipped immediately!
  "createdAt": "2099-01-01T00:00:00Z" // They manipulate the date!
}
```

API5:2023 - Broken Function Level Authorization
```
While not explicit here, 
if we added an admin endpoint like GET /api/insecure/orders/all without an authorization check, 
it would be a classic BFLA flaw. Any user could access a function reserved for administrators.
```

API8:2023 - Security Misconfiguration
```
Leaking detailed exception messages (ex.Message) gives attackers valuable insight into your application's internals, 
such as database schemas, library versions, or file paths.
```

### 1.3 How this Violates ISO 27001: A.14 ?

A.14.2.1 (Secure development policy)
```
This code was clearly written without a policy that mandates input validation, authorization checks, or proper error handling.
```

A.14.2.5 (Secure system engineering principles)
```
The code violates the core principle of "never trust user input." 
It fails to validate data, enforce access control, or calculate critical business values (like the total price) on the server.
```

## 2. Secure code with .NET C#
* Use authentication and authorization
  * Working with [JWT token](https://www.jwt.io/)
* Proper data transfer objects (DTOs)
* Server-side logic 

### 2.1 Security Improvements
* Authentication ([Authorize]): All endpoints are now protected
* Authorization (BOLA Fixed): In GetOrder, we now explicitly check if the UserId from the JWT token matches the UserId on the order record. An attacker can no longer access orders that don't belong to them
* No Mass Assignment (BOPLA Fixed): The CreateOrder endpoint now uses a CreateOrderRequest DTO
* Secure Error Handling: Although not shown in a try-catch
* Principle of Least Privilege: The DTO approach ensures the client only provides the absolute minimum data required to perform the action.

### 2.2 Use proper validation
* [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
* [C3: Validate all Input & Handle Exceptions](https://top10proactive.owasp.org/archive/2024/the-top-10/c3-validate-input-and-handle-exceptions/)
* [Fluentvalidation](https://docs.fluentvalidation.net/en/latest/start.html)



