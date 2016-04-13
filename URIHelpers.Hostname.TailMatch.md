#[URIHelpers](https://github.com/charonn0/RB-URI/wiki/URIHelpers).[Hostname](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Hostname).TailMatch

##Method Signature
```vbnet 
 Function TailMatch(OtherHost As URIHelpers.Hostname, BinaryCompare As Boolean = True) As Boolean
```

##Remarks
Returns `True` if `Self` and `OtherHost` end in the same subdomains. 

For example, `www.example.com` tail matches `www.example.com`, `example.com`, and `api.www.example.com`; but not `api.example.com` or `www.example.net`.