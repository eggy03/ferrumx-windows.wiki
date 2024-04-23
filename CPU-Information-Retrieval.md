This page showcases how to utilize the Win32_Processor class to gather CPU information within your Java application.

Take a look at the following code:

```java
import java.io.IOException;
import java.util.List;
import java.util.Map;

import com.ferrumx.system.hardware.Win32_Processor;


public class CPUTest {
	public static void main(String[] args) throws IOException, IndexOutOfBoundsException{
		List<String> deviceIDs = Win32_Processor.getProcessorList();
		Map<String, String> currentCPU;
		
		System.out.println(deviceIDs);
		
		for(String currentID : deviceIDs) {
			currentCPU = Win32_Processor.getCurrentProcessor(currentID);
			for(Map.Entry<String, String> entry: currentCPU.entrySet())
				System.out.println(entry.getKey()+": "+entry.getValue());
			System.out.println();
	    }
     }
}
```

The `Win32_Processor` class has two functions:
1. getProcessorList()
2. getCurrentProcessor(String deviceID)

`getProcessorList()` fetches a list of IDs for the CPUs physically available in your system.
`getCurrentProcessor(String deviceID)` iterates through each CPUID and collects a handful of properties and their values
