This page showcases how to utilize the `Win32_BIOS` class to gather BIOS information within your Java application.

Take a look at the following code:

```java
import java.io.IOException;
import java.util.Map;

import com.ferrumx.system.hardware.Win32_BIOS;

public class BIOSTest {
	
	public static void main(String[] args) throws IndexOutOfBoundsException, IOException {
		Map<String, String> BIOS = Win32_BIOS.getPrimaryBIOS();
		for(Map.Entry<String, String> entry: BIOS.entrySet())
			System.out.println(entry.getKey()+": "+entry.getValue());
	}

}
```

The `Win32_BIOS` class has one function:
1. [getPrimaryBIOS](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_BIOS.html#getPrimaryBIOS())()

`getPrimaryBIOS()` fetches few properties of your main BIOS in the form of a Map, which you can iterate to get all the properties and their values.

To learn more, check out [Win32_BIOS](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_BIOS.html)