The URI class is a [REALstudio](http://www.realsoftware.com/realstudio/) class for manipulating and handling [URI's](https://en.wikipedia.org/wiki/Uniform_resource_identifier)'s.

URI instances may be converted to and from Strings as well as directly compared to other URI instances for equivalence.

Each Property of the URI class represents a member of the actual URI being parsed; they may be manipulated independently of one another and in any order.

Assigning a string value to an instance of the URI class re-parses the entire URI using the assigned string. For example:

     Dim t As New URI("http://www.example.com?hello=world") 't is now "http://www.example.com?hello=world"
     t = "https://www.example.net" 't is now "https://www.example.net"


Manipulating the properties individually, however, does not re-parse the URI:

     Dim t As New URI("http://www.example.net/foo/bar.bat?Frell=27#Main") //Create a URI  `
     t.FQDN = "www.example.com" 'Change the domain
     t.Fragment = "" 'Remove the fragment
     ReDim t.Arguments(-1)  'Remove arguments
     t.Protocol = "https" 'Change the protocol
     't is now: "https://www.example.com/foo/bar.bat"
