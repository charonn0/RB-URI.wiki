# [URIHelpers](https://github.com/charonn0/RB-URI/wiki/URIHelpers).[Arguments](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Arguments).Operator_Subscript

## Method Signatures
```vbnet
 Function Operator_Subscript(Index As Integer) As Pair
 Sub Operator_Subscript(Index As Integer, Assigns NewArg As Pair)
```

## Remarks
Using this method, you can read/write arguments in the list using array notation and the Pair class.

## Example
```vbnet
 Dim a As URIHelpers.Arguments = "foo=bar"
 a(0) = "boo":"far"
```