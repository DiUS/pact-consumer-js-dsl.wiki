Note: This will only work with verifications done by the Ruby Pact library, because it uses a Ruby specific way of serialising the structure.

# Match based on type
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