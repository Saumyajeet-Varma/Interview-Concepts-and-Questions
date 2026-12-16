# **Validation**

Validation checks whether incoming data follows rules.  
We reject request if validation fails.

**Common validation checks:**

* Required field
* Type checking (String, Number)
* Format (Email, Phone)
* Length (Password min 8 chars)
* Range (age: 1-120)
* Enum
* Custom rules

# **Transformation**

Transformation changes data into a usable format.  
We accept request but modify values.

**Common transformation:**

* Trim email
* Lowercase email
* Convert age to number

# **Validation vs Transformation**

| Validation | Transformation |
| :---- | :---- |
| Checks correctness | Changes format |
| Rejects bad data | Fixes/Normalise data |
| Returns error | Returns modified data |
| “Is it valid ?” | “Correct it” |

# **Client side Process and Server side Process**

### Client side validations

Validations done in the browser before sending request are client side validations.  
Purpose:

* Better UX (Instant feedback)
* Reduce unnecessary API calls
* Faster response

### Server side validations

Validation done after the request reaches the server are server side validations.  
Why ? Because client side validation can be bypassed:

* Disable JS
* Use Postman
* Curl request
* Modify request manually
* Intercept with proxy

So server must validate again, for security purpose and to maintain data integrity

### Server side Transformations

Server normalizes data before processing

### Client side vs Server side validation

| Client side validation | Server side validation |
| :---- | :---- |
| UX improvement | Security enforcement |
| Optional | Mandatory |
| Fast | Slightly slower |
| Can be bypassed | Cannot be bypassed |
| Runs in browser | Runs in backend |

### Complete flow

1. User input
2. Client side validation
3. Send request
4. Server side validation
5. Server side transformation
6. Business logic
7. DB
