# [URIHelpers](https://github.com/charonn0/RB-URI/wiki/URIHelpers).[RemotePath](https://github.com/charonn0/RB-URI/wiki/URIHelpers.RemotePath).Operator_Convert

## Method Signatures
```vbnet 
 Sub Operator_Convert(NewPath As String)
```

## Remarks
Parses the passed string value as remote file path in URI format, and populates the instance. Use this in lieu of the Class Constructor.

## Example
```vbnet
 Dim p As URIHelpers.RemotePath = "/bin/index.html" ' construct a RemotePath instance
```