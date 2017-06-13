# [URIHelpers](https://github.com/charonn0/RB-URI/wiki/URIHelpers).EMailAddress

## Class Declaration
```vbnet
 Public Class EMailAddress
```

## Remarks
This class represents single e-mail address.

## Methods
* [IsLegal](https://github.com/charonn0/RB-URI/wiki/URIHelpers.EMailAddress.IsLegal)
* [Operator_Convert](https://github.com/charonn0/RB-URI/wiki/URIHelpers.EMailAddress.Operator_Convert)
* [ToString](https://github.com/charonn0/RB-URI/wiki/URIHelpers.EMailAddress.ToString)

## Properties
* [Host As Hostname](https://github.com/charonn0/RB-URI/wiki/URIHelpers.EMailAddress.Host)
* [Username As String](https://github.com/charonn0/RB-URI/wiki/URIHelpers.EMailAddress.Username)


## Example
```vbnet
 Dim a As URIHelpers.EMailAddress = "webmaster@example.com" 
 If a.IsLegal Then
   MsgBox(a.Username)
 Else
   "Not an email address"
 End If
 ```