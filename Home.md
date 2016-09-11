REST Endpoint tests using curl -v -s


1)
command = $ curl -v -s cst438demo-env23.us-west-2.elasticbeanstalk.com/rest/randomquestion
$ curl -v -s cst438demo-env23.us-west-2.elasticbeanstalk.com/rest/randomquestion
* About to connect() to cst438demo-env23.us-west-2.elasticbeanstalk.com port 80 (#0)
*   Trying 52.37.98.0... connected
* Connected to cst438demo-env23.us-west-2.elasticbeanstalk.com (52.37.98.0) port 80 (#0)
> GET /rest/randomquestion HTTP/1.1
> User-Agent: curl/7.19.7 (i386-redhat-linux-gnu) libcurl/7.19.7 NSS/3.21 Basic ECC zlib/1.2.3 libidn/1.18 libssh2/1.4.2
> Host: cst438demo-env23.us-west-2.elasticbeanstalk.com
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Sat, 10 Sep 2016 23:59:45 GMT
< Server: Apache-Coyote/1.1
< Content-Type: text/plain
< Content-Length: 14
<
* Connection #0 to host cst438demo-env23.us-west-2.elasticbeanstalk.com left intact
* Closing connection #0
What is 5 + 5?

2)
command = $ curl -G -v "http://cst438demo-env23.us-west-2.elasticbeanstalk.com/rest/testanswer" --data-urlencode "A=blue" --data-urlencode "Q=What color is the sky?"
* About to connect() to cst438demo-env23.us-west-2.elasticbeanstalk.com port 80 (#0)
*   Trying 52.37.98.0... connected
* Connected to cst438demo-env23.us-west-2.elasticbeanstalk.com (52.37.98.0) port 80 (#0)
> GET /rest/testanswer?A=blue&Q=What%20color%20is%20the%20sky%3F HTTP/1.1
> User-Agent: curl/7.19.7 (i386-redhat-linux-gnu) libcurl/7.19.7 NSS/3.21 Basic ECC zlib/1.2.3 libidn/1.18 libssh2/1.4.2
> Host: cst438demo-env23.us-west-2.elasticbeanstalk.com
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Sun, 11 Sep 2016 00:15:02 GMT
< Server: Apache-Coyote/1.1
< Content-Type: text/plain
< Content-Length: 17
<
* Connection #0 to host cst438demo-env23.us-west-2.elasticbeanstalk.com left intact
* Closing connection #0
Answer is correct

3)
command = $ curl -G -v "http://cst438demo-env23.us-west-2.elasticbeanstalk.com/rest/testanswer" --data-urlencode "A=Green" --data-urlencode "Q=What color is the sky?"
* About to connect() to cst438demo-env23.us-west-2.elasticbeanstalk.com port 80 (#0)
*   Trying 52.37.98.0... connected
* Connected to cst438demo-env23.us-west-2.elasticbeanstalk.com (52.37.98.0) port 80 (#0)
> GET /rest/testanswer?A=Green&Q=What%20color%20is%20the%20sky%3F HTTP/1.1
> User-Agent: curl/7.19.7 (i386-redhat-linux-gnu) libcurl/7.19.7 NSS/3.21 Basic ECC zlib/1.2.3 libidn/1.18 libssh2/1.4.2
> Host: cst438demo-env23.us-west-2.elasticbeanstalk.com
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Sun, 11 Sep 2016 00:17:34 GMT
< Server: Apache-Coyote/1.1
< Content-Type: text/plain
< Content-Length: 21
<
* Connection #0 to host cst438demo-env23.us-west-2.elasticbeanstalk.com left intact
* Closing connection #0
Answer is not correct
