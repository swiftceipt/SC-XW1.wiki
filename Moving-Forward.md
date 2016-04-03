# Testing

### Interaction

We need to have an automated tested suite that preferably echoes the [Cucumber testing we did in 272](https://github.com/SivanMehta/67-272-Bread-Express-Phase-5/blob/master/features/level_5.feature). Maybe we can use [this npm module](https://www.npmjs.com/package/cucumber) to do so.

We should be able to walk through the basic interactions of this app which include:

- register (can use different credentials)
- login (can use dummy credentials)
- See the receipts from the SC Database
- Do the CRUD operations on folders
- Move around receipts into and out of folders
- See some nifty graphs

### Security 

We also need to make sure everything is OK when interacting over https, perhaps we can use [this](http://www.sitepoint.com/how-to-use-ssltls-with-node-js/) tutorial to spur our movement towards security. Additionally, the [pem npm module](https://www.npmjs.com/package/pem) may help us in testing https locally.

# Deployment

We need to set up some form of easy configuration so Kevin can easily deploy it without an extra scripts needed. These will probably reside in a `/config` folder that is not exposed to the public via Github, but rather baked into an Amazon EC2 instance.

This should probably contain:

- a `.pem` file to properly secure the https functionality of the site
- any API keys that we're using for Google Maps, Plot.ly, etc...
- the SC endpoint so Kevin can easily move the backend server to point towards a production server