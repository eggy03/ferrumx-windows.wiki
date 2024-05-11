## About
CIM_ML works the same way as CIM_SL, except, it can fetch multiple properties at once, instead of a single property.
The predefined classes in this wrapper use CIM_ML to fetch a list of properties exposed by the Win32 Provider classes.

_**NOTE:**_ Win32 Provider classes of WMI expose a lot of propertes, a lot of which have not been programmed to fetch in the [pre-defined](https://github.com/Egg-03/FerrumX/wiki#getting-parsed-information-with-pre-built-classes) classes. You can use the CIM_ML class to program your own class that fetches the properties not available in the [pre-defined](https://github.com/Egg-03/FerrumX/wiki#getting-parsed-information-with-pre-built-classes) classes.

## Description
The CIM_ML has 4 functions:
* [getID](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/formatter/cim/CIM_ML.html#getID(java.lang.String,java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) win32Class, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) Key)
* [getIDWhere](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/formatter/cim/CIM_ML.html#getIDWhere(java.lang.String,java.lang.String,java.lang.String,java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) win32Class, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) determinantProperty, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) determinantValue, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) extractProperty)
* [get](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/formatter/cim/CIM_ML.html#get(java.lang.String,java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) win32Class, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) attributes)
* [getWhere](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/formatter/cim/CIM_ML.html#getWhere(java.lang.String,java.lang.String,java.lang.String,java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) win32Class, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) determinantProperty, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) determinantValue, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) attributes)

We'll see the usage of each function with the help of examples.
To know more, check out the [documentation](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/formatter/cim/CIM_ML.html)

## Demonstration
For demonstration, we'll take the help of [Win32_Baseboard](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-baseboard) and [Win32_NetworkAdapter](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-networkadapter) class.

Take a look at the following code: 
```java
import java.io.IOException;
import java.util.Map;

import com.ferrumx.formatter.cim.CIM_ML;

public class CIM_ML_Test {

	public static void main(String[] args) throws IndexOutOfBoundsException, IOException {
		Map<String, String> mb = CIM_ML.get("Win32_Baseboard", "Manufacturer, Model, Product, SerialNumber, Version");
		for(Map.Entry<String, String> board : mb.entrySet()) {
			System.out.println(board.getKey()+": "+board.getValue());
		}
	}
}
```
The following output is obtained:

![image](https://github.com/Egg-03/FerrumX/assets/111327101/cd7c9aa8-42ad-4197-91a7-100850dfd0b8)

`CIM_ML.get()` is useful where there can be only one possible object of a class. There can only be one motherboard for a given computer. Now, if we look at Network Adapters, there can be multiple Network Adapters in a single computer.

Now look at the following code: 

```java
import java.io.IOException;
import java.util.List;

import com.ferrumx.formatter.cim.CIM_ML;

public class CIM_ML_Test {

	public static void main(String[] args) throws IndexOutOfBoundsException, IOException {
		List<String> adapterList = CIM_ML.getID("Win32_NetworkAdapter", "DeviceID");
		for(String list: adapterList) {
			System.out.println("Adapter: "+list);
		}
	}
}
```

The above code block provides the following output (Results may vary by system):

![image](https://github.com/Egg-03/FerrumX/assets/111327101/c2587e47-6ff3-416f-93f5-bbc6242bc844)

There seems to be 14 adapters in total, some physical, rest virtual, some enabled, the rest disabled, some with internet enabled, the rest, with internet disabled, each having their own set of properties.
`CIM_ML.getID()` has fetched the list of all adapter IDs without any sort of filterting conditions.

