## About
WARNING: We highly recommend that you read the Wiki about the pre-built classes before reading about CIM_SL and CIM_ML.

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
This code will query "Win32_MotherboardDevice" class and fetch the value of the property "PNPDeviceID".

Now, for our next function, we'll take the example of [Win32_PhysicalMemory](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-physicalmemory).
Let's say, Win32_PhysicalMemory has identified that there are two RAM sticks in your device and their **_"Tag"_** properties are identified to be _"Physical Memory 0"_ and _"Physical Memory 2"_ respectively. Now, say you want to determine the **"Capacity"** property of of Physical Memory 2. Take a look at the following code:

```java
import java.io.IOException;

import com.ferrumx.formatter.cim.CIM_SL;

public class Win32_PhysicalMemory {

	public static void main(String[] args) throws IndexOutOfBoundsException, IOException {
		String memoryCapacity = CIM_SL.getWhere("Win32_PhysicalMemory","Tag", "Physical Memory 2", "Capacity");
		System.out.println(memoryCapacity);
	}

}

```

`CIM_SL.getWhere("Win32_PhysicalMemory","Tag", "Physical Memory 2", "Capacity");` This roughly translates to: Get "Capacity" of the RAM Stick whose "Tag" is "Physical Memory 2", in "Win32_PhysicalMemory" class.
