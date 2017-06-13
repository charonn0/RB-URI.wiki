# [URIHelpers](https://github.com/charonn0/RB-URI/wiki/URIHelpers).IsLiteralV4

## Method Signature
```vbnet
 Protected Function IsLiteralV4(Hostname As String) As Boolean
```

## Remarks
Returns `True` if the specified host name is actually an IPv4 address (e.g. `192.168.0.1`). Pass the hostname _only_, not the complete URL.