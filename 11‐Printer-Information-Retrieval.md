This page showcases how to utilize the `Win32_Printer` class to gather Printer information within your Java application.

Take a look at the following code:

```java
import java.io.IOException;
import java.util.List;
import java.util.Map;

import com.ferrumx.system.hardware.Win32_Printer;


public class PrinterTest {
	public static void main(String[] args) throws IOException, IndexOutOfBoundsException{
		List<String> deviceIDs = Win32_Printer.getDeviceIDList();
		Map<String, String> currentPrinter;
		
		System.out.println(deviceIDs);
		
		for(String currentID : deviceIDs) {
			currentPrinter = Win32_Printer.getCurrentPrinter(currentID);
			for(Map.Entry<String, String> entry: currentPrinter.entrySet())
				System.out.println(entry.getKey()+": "+entry.getValue());
			System.out.println();
	    }
	}
}
```

The `Win32_Printer` class has two functions:
1. [getDeviceIDList](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_Printer.html#getDeviceIDList())()
2. [getCurrentPrinter](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_Printer.html#getCurrentPrinter(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) deviceID)

`getDeviceIDList()` fetches a list of all printer IDs found in your system while `getCurrentPrinter(String deviceID)` iterates through all these IDs and fetches properties for each of those printers.

To learn more, check out [Win32_Printer](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_Printer.html)