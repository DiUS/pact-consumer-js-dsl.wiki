Please read about using regular expressions and type based matching [here][flexible-matching] before continuing.

Note: The following will only work with verifications done by the Ruby Pact library, because it uses a Ruby specific way of serialising the data structure.

# Match by regular expression
Define this function (it will be added to Pact soon).

```javascript
function term(term) {
  return {
    "json_class": "Pact::Term",
    "contents" : value,
    "data": {
      "generate": term.generate,
      "matcher": {
        "json_class": "Regexp",
        "o": 0,
        "s": term.matcher
      }
    }
  };
}
```

Remember that the mock service is written in Ruby, so the regular expression must be in a Ruby format, not a Javascript format.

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
          guid: term({matcher: "\\d{16}", generate: "1111222233334444"})
        }
      ]
    }
  );
```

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

[flexible-matching]: https://github.com/realestate-com-au/pact/wiki/Regular-expressions-and-type-matching-with-Pact
