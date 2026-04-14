HTTP >> Hyper-text transport protocol
HTTPS >> Hyper-text transport protocol secure

HTTP == rules for communicate/transmitting-webpage-data between web server and web browser.
HTTPS == encrypt(no one know except you) what you send/recieve, assurance that you connect the right web server not fake one.

URL >> Unifirm Resource Locator , an instruction on how to access a resource on the internet.
  
  http://User:password@google.com:80/wiki-how?id=1#line23 (not all of the is used in every request)
  * http:// >> port used (http/https/ftp)
  * User:password@ >> user-service-authentication
  * google.com: >> host/domain/IP address the server you wish to connect
  * 80/ >> connection port (http-80, https-443)
  * wiki-how? >> file name/location, where we want to go
  * id=1# >> which parameter we want to receive
  * line23 >> exact location in there

HTTP Methods >> what client wanna do (intend) 
  * GET >> get information from web server
  * POST >> data submition, creating new record
  * PUT >> updating information
  * DELETE >> deleting something

HTTP Status COde >> show the client's request outcome + direct/handle the issue
  common one:
  * 200-299 >> success
  * 300-399 >> redirection (redirect the request to another resource/webpage/website)
  * 400-499 >> client error (400 = bad-request sth wrong/missing , 401 = not-authorised not-allowed-unless-login, 403 = forbidden prmission-needed, 404 = page-not-found, 405 = method-not-allowed use get instead of post to creat account.  
  * 500-599 >> server error (500 = internal-service-error nid how to handle it, 503 = service-unavailable overload server/down for maintance

Headers >> they are optional butthey are crucial to properly displaying the website, avoid misinterpretation.
  Request Header:
  * host >> specifies which website to prevent the delivery of the default page
  * user-agent >> tells the server about the browser, version to ensure the compatibility (HTML,CSS,...).
  * content-length >> tells the serer aabout the size of the request to ensure it can handle data, the server can make sure nno data is missing.
  * accept-encoding >> the type of compression the browser csn support.
  Response Header:
  * set-cookie >> information to store
  * cache-control >> how long to store that content before requesting again.
  * content-type >> the browser would know how to process the data as it know what data is being returned.
  * content-encoding >> type of compression

Cookies >> piece of data stored on the client-side while browsing, they are for remembering information about the user. they can store user performance,tracking activity, login information for analysing.
  type of cookies:
  * session >> deleted after closing the browser
  * persistant >> stored for a specified duration

## Day 2 of my progression
    
