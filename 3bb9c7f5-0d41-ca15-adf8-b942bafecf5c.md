# BitCharger.Charge Method (String)
 

Charges the bits of *source* into internal buffer.

**Namespace:**&nbsp;<a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters</a><br />**Assembly:**&nbsp;Plexdata.BitCharger (in Plexdata.BitCharger.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public void Charge(
	string source
)
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: System.String<br />A string containing the bits to charge.</dd></dl>

#### Implements
<a href="4dd12305-6c8d-ef57-1211-22fc2835a2f2">IBitCharger.Charge(String)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>ArgumentException</td><td>This exception is thrown in all cases if provided source buffer is considered as invalid.</td></tr></table>

## Remarks

This method charges the bits of source into internal buffer.

The source buffer should only include zeros and ones. It is allowed that the source buffer starts with "0b", the binary literal marker. Furthermore, using underscores, dashes and spaces is possible as well. But any other character is not allowed and will be treated as binary zero.


## See Also


#### Reference
<a href="f19d5409-cbc7-27b9-94f0-08ad22e1b6d4">BitCharger Class</a><br /><a href="7d20af8f-c976-fdb7-3271-f72ee862b5e3">Charge Overload</a><br /><a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters Namespace</a><br /><a href="b1a6d79f-30fe-2c9c-16bf-7670edf76c72">BitCharger.Charge(String, Boolean)</a><br />