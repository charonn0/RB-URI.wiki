# [URIHelpers](https://github.com/charonn0/RB-URI/wiki/URIHelpers).SchemeToPort

## Method Signature
```vbnet
 Protected Function SchemeToPort(Scheme As String) As Integer
```

## Remarks
Returns the default port number for the specified scheme. For example:

```vbnet
 Dim port As Integer = URIHelpers.SchemeToPort("https") ' port=443
```