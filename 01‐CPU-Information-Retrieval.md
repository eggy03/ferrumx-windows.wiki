This page showcases how to utilize the `Win32_Processor`, `Win32_CacheMemory` and `Win32_AssociatedProcessorMemory` classes to gather CPU information within your Java application.

### PART 1: CPU Info Retrieval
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
1. [getProcessorList](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_Processor.html#getProcessorList())()
2. [getCurrentProcessor](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_Processor.html#getCurrentProcessor(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) deviceID)

`getProcessorList()` fetches a list of IDs for the CPUs physically available in your system.
`getCurrentProcessor(String deviceID)` iterates through each CPUID and collects a handful of properties and their values

Learn more about [Win32_Processor](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_Processor.html)

### PART 2: CPU Cache Info retrieval
Now, take a look at this code:

```java
import java.io.IOException;
import java.util.List;
import java.util.Map;

import com.ferrumx.system.associatedclasses.Win32_AssociatedProcessorMemory;
import com.ferrumx.system.hardware.Win32_CacheMemory;
import com.ferrumx.system.hardware.Win32_Processor;

public class CacheMemory {

	public static void main(String[] args) throws IOException, IndexOutOfBoundsException {
		List<String> cpuID = Win32_Processor.getProcessorList();
		List<String> cacheID = null;
		
		Map<String, String> cache = null;
		
		for(String id:cpuID) {
			cacheID = Win32_AssociatedProcessorMemory.getCacheID(id);
			for(String currentCacheID:cacheID) {
				cache = Win32_CacheMemory.getCPUCache(currentCacheID);
				for(Map.Entry<String, String> currentCache: cache.entrySet())
					System.out.println(currentCache.getKey()+": "+currentCache.getValue());
				System.out.println();
			}
		}	
	}
}
```
The Win32_AssociatedProcessorMemory class has 1 function:
1. `getCacheID(String cpuID)`

The Win32_CacheMemory class has 1 function:
1. `getCPUCache(String cacheID)`

Learn more about [Win32_AssociatedProcessorMemory](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_AssociatedProcessorMemory.html) and [Win32_CacheMemory](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_CacheMemory.html)

For each `cpuID` fetched by `Win32_Processor.getProcessorList()`, `Win32_AssociatedProcessorMemory` fetches all the CPU Cache ID's found in a particular CPU of the given ID. Those IDs are then passed on to `Win32_CacheMemory.getCPUCache` to fetch Cache information for each CPU.
