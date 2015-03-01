Session API
------------

How-to
-----------

Login to get private token

``` js
    var Session= require("gitlb-yaac/session");

    //**Login to get private token
    new Session({ url:   'http://example.com'}))
              .create( {
                  login:"usernmae/email",
                  email: "email@id.com",
                  password: "MySecret"},
                function(err,res,result){
                  if( !err && res.statusCode === "201" ){
                        console.log( result.private_token );
                    }
                });

```


Read more [here](http://doc.gitlab.com/ce/api/session.html)
