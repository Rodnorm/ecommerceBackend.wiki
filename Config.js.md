Last but not least. To get it working properly you'll need some personal data which I have left, for obvious reasons, out of this repo. But anyway here is what you must do.

Create a file named config.js inside `/src`. This file must contain to following information: 

* The connection string to your mongoDB database
* The sendGridKey of your app registered in your personal account in sendgrid.com
* SALT_KEY which is a guid code to encode your data, for test purposes you can use https://www.guidgenerator.com/
* EMAIL_TMPL which is the template of the email you'll send to your customer

Here's an example of how the config.js file should look like:

-------------------------------------------------------------------------------------------------------------------
```
global.SALT_KEY = 'place your guid code here';
global.EMAIL_TMPL = 'create some html to your email here';

module.exports = {
    connectionString: 'place your connectionString from mongoDB here',
    sendgridKey: 'place your sendGridKey here';
}
```
-------------------------------------------------------------------------------------------------------------------
Run `npm install` and then `npm run dev` to get it a development server running

******IMPORTANT******
Do not put this file in any repo in github, always have it locally to avoid data breaches.