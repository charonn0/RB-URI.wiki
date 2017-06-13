# [URIHelpers](https://github.com/charonn0/RB-URI/wiki/URIHelpers).[Hostname](https://github.com/charonn0/RB-URI/wiki/URIHelpers.Hostname).Subdomain

## Method Signature
```vbnet 
 Function SubDomain(Index As Integer) As String
 Sub SubDomain(Index As Integer, Assigns NewSubDomain As String)
```

## Remarks
Gets and sets the subdomain at `Index`. The first subdomain (AKA TLD, e.g. `com`, `net`, `org`) is at `Index=0`.