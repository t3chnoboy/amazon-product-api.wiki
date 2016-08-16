In order to use the package, you need to require it.

    amazon = require('amazon-product-api');

Now, you need to create your client object.

    var client = amazon.createClient({
      awsId: "aws ID",
      awsSecret: "aws Secret",
      awsTag: "aws Tag"
    });

To use the API, you need to be a associate. You can sign up or log [here](https://affiliate-program.amazon.com/welcome).

The `awsId`, `awsSecret`, `awsTag` need to be filled with the required information. The `awsId` and `awsSecret` can be found in your [IAM Console](https://console.aws.amazon.com/iam/home?#home), and your `awsTag` can be found on your account page.

Now you've created the client object, you can begin accessing the api. The most common request is an `itemSearch`. This searches amazon with the given input and returns an array of products. An example of a `itemSearch` would be:

    client.itemSearch({
      keywords: 'potter',
      searchIndex: 'DVD',
      responseGroup: 'ItemAttributes,Offers,Images'
    }).then(function(results){
      console.log(results);
    }).catch(function(err){
      console.log(err);
    });

So, using the client, we perform an itemSearch, searching for DVDs which contain the word 'potter'. We're asking for 