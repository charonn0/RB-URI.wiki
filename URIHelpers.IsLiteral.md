#[URIHelpers](https://github.com/charonn0/RB-URI/wiki/URIHelpers).IsLiteral

##Method Signature
```vbnet
 Protected Function IsLiteral(Hostname As String) As Boolean
```

##Remarks
Returns `True` if the specified host name is actually an IPv4 or IPv6 address. Pass the hostname _only_, not the complete URL.