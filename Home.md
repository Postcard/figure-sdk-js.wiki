## Including Figure SDK

```
<script type="text/javascript" src="https://s3-eu-west-1.amazonaws.com/figure-sdk-js/figure-sdk-js.min.js"></script>
```

## Make some requests 

```
figure.portraits.getAllPublic({ query: { first: 2 } }, function(err, res) {
  console.log(res)
})
```