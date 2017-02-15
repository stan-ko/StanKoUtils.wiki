This class is to be used for [premium subscriptions to Google services](https://developers.google.com/maps/premium/overview).  
It is intended to sign Google geocoding request urls. To sing a request url you need your client and a secret key, then just call  
`public static String signUrl(final String client, final String key, final String inputUrl)`  
and it will return a signed url.