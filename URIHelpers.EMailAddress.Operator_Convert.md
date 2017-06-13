# [URIHelpers](https://github.com/charonn0/RB-URI/wiki/URIHelpers).[EMailAddress](https://github.com/charonn0/RB-URI/wiki/URIHelpers.EMailAddress).Operator_Convert

## Method signature
```vbnet
 Sub Operator_Convert(Address As String)
```

## Remarks
Call this method in lieu of the Constructor. Pass the e-mail address (or `mailto:` URI) string.

## Example
```vbnet
  Dim email1 As URIHelpers.EMailAddress = "webmaster@example.net"
  Dim email2 As URIHelpers.EMailAddress = "mailto:webmaster@example.net?subject=""Hello, world!!"""
```