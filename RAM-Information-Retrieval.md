This page showcases how to utilize the `Win32_PhysicalMemory` class to gather Memory information within your Java application.

Take a look at the following code:

```java
import java.io.IOException;
import java.util.List;
import java.util.Map;

import com.ferrumx.system.hardware.Win32_PhysicalMemory;

public class PhysicalMemoryTest {
	public static void main(String[] args) throws IOException, IndexOutOfBoundsException {
		List<String> memoryID = Win32_PhysicalMemory.getTag();
		Map<String, String> memory = null;
		
		System.out.println(memoryID);
		
		for(String id:memoryID) {
			memory = Win32_PhysicalMemory.getMemory(id);
			for(Map.Entry<String, String> entry: memory.entrySet())
				System.out.println(entry.getKey()+": "+entry.getValue());
			System.out.println();
		}
	}
}
```

The `Win32_PhysicalMemory` class has two functions:
1. [getTag()](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_PhysicalMemory.html#getTag())
2. [getMemory](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_PhysicalMemory.html#getMemory(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) memoryID)

`getTag()` fetches a list of all physical memory IDs installed in your system while `getMemory()` iterates through all these IDs and fetches properties for each of those IDs

To learn more, check out [Win32_PhysicalMemory](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_PhysicalMemory.html)