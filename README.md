# Ecom API Project — Postman Collection

A Postman collection that tests a complete ecommerce API flow — **login → fetch product → add to cart → view cart** — built against the public [DummyJSON](https://dummyjson.com) API. It demonstrates environment variables, chained requests, authentication, and automated test assertions.

## What This Project Covers

- Sending `GET` and `POST` requests with JSON bodies
- Environment variables for config and state (`base_url`, `token`, `product_id`, `cart_id`)
- Bearer token authentication using a token captured from a login response
- Post-response scripts to extract data from one response and reuse it in later requests
- Automated test assertions (`pm.test`) for status codes and response data
- Running the full flow with the Collection Runner

## Tech / Tools Used

- [Postman](https://www.postman.com/)
- [DummyJSON](https://dummyjson.com) — free fake REST API for testing (no real backend required)

## Collection Structure

```
Ecom API Project
├── Login API              POST   {{base_url}}/auth/login
├── Get User Profile       GET    {{base_url}}/auth/me
├── Get Product            GET    {{base_url}}/products
├── Add to cart            POST   {{base_url}}/carts/add
└── Get cart details       GET    {{base_url}}/carts/{{cart_id}}
```

## Environment — `MyEnv1`

| Variable    | Description                                      |
|-------------|---------------------------------------------------|
| `base_url`  | `https://dummyjson.com`                            |
| `token`     | Access token, captured automatically after login   |
| `product_id`| Product ID, captured automatically from Get Product|
| `cart_id`   | Cart ID, captured automatically after Add to cart   |

> Note: `token`, `product_id`, and `cart_id` are **not typed in manually** — they're set automatically by post-response scripts as the requests run in order. See below.

![Environment variables in MyEnv1](screenshots/01-environment-variables.png)

## Request-by-Request Walkthrough

### 1. Login API — `POST /auth/login`

**Body:**
```json
{
  "username": "emilys",
  "password": "emilyspass"
}
```

![Login request and 200 OK response with accessToken](screenshots/02-login-request-response.png)

**Post-response Script** — captures the access token into the environment so every later request can use it:
```javascript
let jsonData = pm.response.json();
pm.environment.set("token", jsonData.accessToken);
console.log(pm.environment.get("token"));
```

![Post-response script setting the token variable, confirmed in console](screenshots/03-login-postresponse-script.png)

### 2. Get User Profile — `GET /auth/me`

**Authorization:** Bearer Token → `{{token}}`

Confirms the captured token actually authenticates — Postman auto-builds the `Authorization: Bearer <token>` header from the environment variable.

![Bearer Token auth using {{token}}, 200 OK response](screenshots/04-get-user-profile-bearer-auth.png)

### 3. Get Product — `GET /products`

**Post-response Script** — grabs the first product's ID from the response list and stores it for later:
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

let jsonData = pm.response.json();
pm.environment.set("product_id", jsonData.products[0].id);
```

![Get Product script and passing test](screenshots/05-get-product-script.png)

### 4. Add to cart — `POST /carts/add`

**Body** (uses the captured `product_id`):
```json
{
  "userId": 1,
  "products": [
    {
      "id": {{product_id}},
      "quantity": 4
    }
  ]
}
```

![Add to cart request body using {{product_id}}](screenshots/06-add-to-cart-body.png)

**Tests:**
```javascript
pm.test("Status code is 201", function () {
    pm.response.to.have.status(201);
});

let jsonData = pm.response.json();
pm.test("Cart has products", function () {
    pm.expect(jsonData.products.length).to.be.above(0);
});
pm.environment.set("cart_id", jsonData.id);
```

![Add to cart tests passing (201 Created, 2/2)](screenshots/07-add-to-cart-tests.png)

### 5. Get cart details — `GET /carts/{{cart_id}}`

**Tests:**
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

let jsonData = pm.response.json();
pm.test("Cart total is valid", function () {
    pm.expect(jsonData.total).to.be.above(0);
});
```

![Get cart details tests passing (2/2)](screenshots/08-get-cart-details-tests.png)

## Running the Collection

1. Import `Ecom-API-Project.postman_collection.json` and `MyEnv1.postman_environment.json` into Postman.
2. Select the **MyEnv1** environment (top-right dropdown).
3. Run requests individually in order (Login → Get User Profile → Get Product → Add to cart → Get cart details), **or**
4. Use the **Collection Runner**: right-click the collection → *Run* → select `MyEnv1` → Run.

## Test Results (Last Run)

| Request           | Status | Tests Passed |
|--------------------|--------|---------------|
| Get Product        | 200    | 1/1           |
| Add to cart         | 201    | 2/2           |
| Get cart details    | 200    | 2/2           |

**All 5 tests passed · 0 errors · Avg. response time 545 ms**

![Collection Runner results — all 5 tests passed](screenshots/09-collection-runner-results.png)

## Repo Structure

```
.
├── README.md
├── .gitignore
├── Ecom-API-Project.postman_collection.json
├── MyEnv1.postman_environment.json
└── screenshots/
    ├── 01-environment-variables.png
    ├── 02-login-request-response.png
    ├── 03-login-postresponse-script.png
    ├── 04-get-user-profile-bearer-auth.png
    ├── 05-get-product-script.png
    ├── 06-add-to-cart-body.png
    ├── 07-add-to-cart-tests.png
    ├── 08-get-cart-details-tests.png
    └── 09-collection-runner-results.png
```

## Notes / Learnings

- Environment variables let the same collection run against different accounts/environments without hardcoding values into each request.
- Post-response scripts chain requests together — the output of one request becomes the input of the next, which mirrors how a real trading/ecommerce client's bot would move through a multi-step flow (auth → fetch data → act → confirm).
- `pm.test(...)` assertions turn manual "does this look right?" checks into repeatable, automatic pass/fail results — useful for confirming a fix works before telling a client to retry.
