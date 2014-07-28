# Client-Side Security
In the README you provide an example of how to generate a security token:

```
var url =  "http://www.payfabric.com/rest/v1/api/token/create";
HttpWebRequest httpWebRequest = WebRequest.Create(url) as HttpWebRequest;
httpWebRequest.ContentType = "application/json; charset=utf-8";
**httpWebRequest.Headers["authorization"] = "5DE0B1D9-213C-4B05-80CA-D8A125977E20|6ytesddd*7";**
...
```

However, in order to generate a security token, you need to provide a Device ID and Password.

Isn't this insecure?

What is the recommended workflow here?
