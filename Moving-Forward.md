# Testing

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

# Known Issues

With our involvement with the project ending today, we neither have the time (nor the capacity in some cases) to address these. We have documented these issues below:

1. The footer is still not sticking to the bottom.
2. Drag and Drop UI is not optimized
    * when you scroll down the receipt list (second column) and you drag the receipt, the dragged item is hidden above the overflow of the content, you can still see the cursor change and the interaction still works, its just you cannot see what you are dragging
3. The Folder API seems to intermittently crash making the functionality inconsistent. This is detailed in [Issue #52](https://github.com/swiftceipt/SC-XW1/issues/52) 
4. The deployed version of the app as of 4/26 is using an old version of `views/receipt.ejs`, despite the rest of the app being good.