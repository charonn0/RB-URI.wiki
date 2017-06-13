# [URIHelpers](https://github.com/charonn0/RB-URI/wiki/URIHelpers).[Arguments](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Arguments).Operator_Convert

## Method Signature
```vbnet
 Sub Operator_Convert(Arguments As String)
```

## Remarks
Parses the passed string value as a list of arguments in URI format, and populates the instance. Use this in lieu of the Class Constructor.

## Example
```vbnet
 Dim a As URIHelpers.Arguments = "arg1=val1&arg2=val2" ' construct an Arguments instance
```