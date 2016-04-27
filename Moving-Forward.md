# Testing

### Interaction

We used the npm modules [`zombie`](http://zombie.js.org/) and [`mocha`](https://mochajs.org/) to test our application. So far we have implemented the following tests through interacting through the app via `zombie`'s "headless" browser:

```
$ ls -1 test/test-*
test/test-content.js
test/test-draganddrop.js
test/test-folders.js
test/test-forget.js
test/test-login.js
test/test-receipts.js
test/test-register.js
test/test-validate.js
```

These all need to be fleshed out to better guarantee correctness (there is no coverage metric for example), but we have provided a demonstrable effort in proving that we have delivered a working product.

# Deployment

We have detailed as much as we could in our [README](https://github.com/swiftceipt/SC-XW1/blob/master/README.md) regarding the setup needed for deployment. So far, deployment to [swiftceipt.com](https://swiftceipt.com/) has been manually done by Kevin whenever a new version of the `master` branch has been completed by the team.