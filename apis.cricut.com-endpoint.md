The host `apis.cricut.com` is not listening on port 80. Only port 443.

The hostname is an AWS Elastic Load Balancing endpoint. Thus, it has multiple IPS:

```
$ dig apis.cricut.com
[..snip..]
;; ANSWER SECTION:
apis.cricut.com.        2391    IN      CNAME   pyrope-a-apis-pub-alb-1932967943.us-west-2.elb.amazonaws.com.
pyrope-a-apis-pub-alb-1932967943.us-west-2.elb.amazonaws.com. 45 IN A 44.241.91.67
pyrope-a-apis-pub-alb-1932967943.us-west-2.elb.amazonaws.com. 45 IN A 44.240.145.119
pyrope-a-apis-pub-alb-1932967943.us-west-2.elb.amazonaws.com. 45 IN A 52.35.53.108
pyrope-a-apis-pub-alb-1932967943.us-west-2.elb.amazonaws.com. 45 IN A 50.112.215.151
pyrope-a-apis-pub-alb-1932967943.us-west-2.elb.amazonaws.com. 45 IN A 52.42.218.221
pyrope-a-apis-pub-alb-1932967943.us-west-2.elb.amazonaws.com. 45 IN A 52.26.149.225
```

### IIS provisioning

IIS appears to be servicing certain endpoints:
```
> GET /materials/MachineFamilies HTTP/2
> Host: apis.cricut.com
> User-Agent: curl/7.58.0
> Accept: */*
> 

< HTTP/2 200 
< date: Sat, 20 Mar 2021 05:47:28 GMT
< content-type: application/json; charset=utf-8
< content-length: 14914
< server: Microsoft-IIS/10.0
< x-stackifyid: V2|[..snip..]
< x-powered-by: ASP.NET
```

### nginx provisioning

nginx appears to be servicing certain endpoints:
```
https://apis.cricut.com/v4/Lookups/GetAppSessionData?appName=Gliese
HTTP/2 200 
date: Sat, 20 Mar 2021 06:43:20 GMT
content-type: application/json; charset=utf-8
content-length: 1026
cache-control: no-cache
pragma: no-cache
expires: -1
set-cookie: SessionID-Prod=074e2c8e-4789-eb11-aac5-0289e077fa8f; expires=Sat, 03 Apr 2021 06:43:20 GMT; domain=.cricut.com; path=/
set-cookie: SelectedCountryID=312; domain=.cricut.com; path=/
set-cookie: Country-Code=US; domain=.cricut.com; path=/
server: nginx
x-powered-by: PHP/5.4.45
access-control-allow-credentials: true
access-control-allow-methods: GET, POST, PUT, DELETE, OPTIONS, HEAD
access-control-expose-headers: X-Content-Length
access-control-allow-headers: Origin, X-Requested-With, Content-Type, Accept
```
