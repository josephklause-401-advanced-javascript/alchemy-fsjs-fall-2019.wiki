In the context of an HTTP transaction, basic access authentication is a method for an HTTP user agent (e.g. a web browser) to provide a user name and password when making a request. 

In basic HTTP authentication, a request contains a header field in the form of Authorization: Basic <credentials>, where credentials is the base64 encoding of id and password joined by a single colon :.

## JSON Web Tokens
JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object.

### JSON Web Tokens formated into three parts sepearated by a .
* header
* payload
* signature

A Typical JWT looks like xxx.yyy.zzz

#### Header
Consists of two parts, 
   * the type of token (which is JWT)  
   * the singing algorithm being used, such as HMAC SHA256 or RSA

#### Payload
contains the claims: statements about an entity and additional data
  * registered
  * punblic
  * private

#### Signature
you need to take the encoded header, the encoded payload, a secret, the algorithm defineid in header, and sign that.
The signature is used to verify the message wasn't changed along the way