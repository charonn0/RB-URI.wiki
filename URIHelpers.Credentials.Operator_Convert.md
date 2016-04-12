#[URIHelpers](https://github.com/charonn0/RB-URI/wiki/URIHelpers).[Credentials](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Credentials).Operator_Convert

##Method Signature
```vbnet
 Sub Operator_Convert(FromString As String)
```

##Remarks
Parses the passed string value as a URI and populates the instance's properties. Use this in lieu of the Class Constructor.

##Example
```vbnet
 Dim u As URI = "http://www.google.com/" ' construct a URI instance
```