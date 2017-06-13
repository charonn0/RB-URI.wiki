# [URIHelpers](https://github.com/charonn0/RB-URI/wiki/URIHelpers).IsLiteralV6

## Method Signature
```vbnet
 Protected Function IsLiteralV6(Hostname As String) As Boolean
```

## Remarks
Returns `True` if the specified host name is probably an IPv6 address (e.g. `[FEDC:BA98:7654:3210:FEDC:BA98:7654:3210]`). Pass the hostname _only_, not the complete URL.