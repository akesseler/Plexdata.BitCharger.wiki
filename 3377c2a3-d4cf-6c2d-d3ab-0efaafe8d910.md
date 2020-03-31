# BitCharger Constructor (IByteOrder, StringBuilder)
 

The cloneable constructor.

**Namespace:**&nbsp;<a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters</a><br />**Assembly:**&nbsp;Plexdata.BitCharger (in Plexdata.BitCharger.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
private BitCharger(
	IByteOrder order,
	StringBuilder buffer
)
```


#### Parameters
&nbsp;<dl><dt>order</dt><dd>Type: <a href="f8d8a50a-911f-1382-b2ab-e9c708214a49">Plexdata.Converters.Abstraction.IByteOrder</a><br />The reference of <a href="f8d8a50a-911f-1382-b2ab-e9c708214a49">IByteOrder</a> to be used to determine actual byte order.</dd><dt>buffer</dt><dd>Type: System.Text.StringBuilder<br />The buffer to get all cloneable data from.</dd></dl>

## Remarks
This constructor is used for any kind of class cloning.

## See Also


#### Reference
<a href="f19d5409-cbc7-27b9-94f0-08ad22e1b6d4">BitCharger Class</a><br /><a href="9a4bb65d-3176-294c-9080-b09f8e210937">BitCharger Overload</a><br /><a href="72978a08-b800-04ca-78c7-f5a85a567727">Plexdata.Converters Namespace</a><br />