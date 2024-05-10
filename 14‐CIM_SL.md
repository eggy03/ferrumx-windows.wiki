## About
This class is one of the two main classes (the other being CIM_ML) which is internally used by the other pre-built classes and functions to retrieve information from specific [Computer System Hardware Classes](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/computer-system-hardware-classes) and [Operating System Classes](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/operating-system-classes) of WMI.
The way this class works is that you pass the actual Win32 Provider classname and a property you want to extract, as parameters to the CIM_SL class and it fetches that property value for you. Optionally, you can add a third parameter to narrow down which object's property you want to obtain.

For more information, see: https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-provider

![image](https://github.com/Egg-03/FerrumX/assets/111327101/95d60d86-ef52-4c55-ba20-e89bf7bbbfc4)

## Description
The CIM_ML class has two functions:
* [get](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/formatter/cim/CIM_SL.html#get(java.lang.String,java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) WMI_Class, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) WMI_Attribute)
* [getWhere](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/formatter/cim/CIM_SL.html#getWhere(java.lang.String,java.lang.String,java.lang.String,java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) WMI_Class, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) determinantProperty, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) determinantValue, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) WMI_Attribute)

We'll see the usage of these functions in the Example section. For more information on CIM_SL, visit the [documentation](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/formatter/cim/CIM_SL.html)

## Examples
Let us take the example of [Win32_MotherboardDevice](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-motherboarddevice) class
We'll use the CIM_SL's `get()` function to retrieve the property called: _**"PNPDeviceID".**_

```java
import java.io.IOException;

import com.ferrumx.formatter.cim.CIM_SL;

public class Win32_MotherboardDevice {

	public static void main(String[] args) throws IndexOutOfBoundsException, IOException {
		String ID = CIM_SL.get("Win32_MotherboardDevice", "PNPDeviceID");
		System.out.println(ID);
	}
}
```
This code will output your motherboard's PNP Device ID in the form of String.