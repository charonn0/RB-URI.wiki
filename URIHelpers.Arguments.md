# [URIHelpers](https://github.com/charonn0/RB-URI/wiki/URIHelpers).Arguments

## Class Declaration
```vbnet
 Public Class Arguments
```

## Remarks
This class represents an array of URL arguments, AKA the query string. 

## Methods
* [Append](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Arguments.Append)
* [Count](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Arguments.Count)
* [IndexOf](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Arguments.IndexOf)
* [Insert](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Arguments.Insert)
* [Name](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Arguments.Name)
* [Operator_Convert](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Arguments.Operator_Convert)
* [Operator_Redim](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Arguments.Operator_Redim)
* [Operator_Subscript](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Arguments.Operator_Subscript)
* [Remove](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Arguments.Remove)
* [ToString](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Arguments.ToString)
* [Value](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Arguments.Value)

## Example
```vbnet
 Dim a As URIHelpers.Arguments = "ag1&arg2=2&arg3=hello, world!" 
 If a.Name(0) = "arg1" Then ' read the argument name at index=0
   a.Value(0) = "1"         ' write the argument value at index=0
 End If

 ' properties are encoded only when serialized
 Dim s As String = a.ToString()
 ' s contains "?ag1&arg2=2&arg3=hello%2C%20world%21"
 s = a.Value(a.Count - 1)
 ' s contains "Hello, world!"

 ' an arguments instance can also be accessed as an array of pairs
 a(1) = "newarg":"newvalue"
 ```