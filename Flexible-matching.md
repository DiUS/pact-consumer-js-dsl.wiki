
Define this function (it will be added to Pact soon).
```javascript
function somethingLike(value) {
  return {
    "json_class": "Pact::SomethingLike",
    "contents" : value
  };
}
```

```javascript

provider
  .given('there is a product')
  .uponReceiving("request for products")
  .withRequest({
    method: "get",
    path: "/products"
  })
  .willRespondWith(
    200,
    {},
    {
      "collection": [
        {
          id: somethingLike(1)
        }
      ]
    }
  );
```