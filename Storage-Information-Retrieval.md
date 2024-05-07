This page showcases how to utilize the `Win32_DiskDrive`, `Win32_DiskDriveToDiskPartition` and `Win32_LogicalDiskToPartition` classes to gather Disk information within your Java application.

Take a look at the following code:

```java
import java.io.IOException;
import java.util.List;
import java.util.Map;

import com.ferrumx.system.hardware.Win32_DiskDrive;
import com.ferrumx.system.operating_system.Win32_DiskDriveToDiskPartition;
import com.ferrumx.system.operating_system.Win32_LogicalDiskToPartition;

public class DiskDriveTest {

	public static void main(String[] args) throws IOException, IndexOutOfBoundsException{
		List<String> diskID = Win32_DiskDrive.getDriveID();
		List<String> diskPartition;
		Map<String, String> disk = null;
		
		System.out.println(diskID);
		
		for(String id:diskID) {
			disk = Win32_DiskDrive.getDrive(id);
			diskPartition = Win32_DiskDriveToDiskPartition.getPartitionList(id);
			for(Map.Entry<String, String> entry: disk.entrySet())
				System.out.println(entry.getKey()+": "+entry.getValue());
			
			for(String currentPartition: diskPartition) {
				System.out.println("Partition: "+currentPartition+", Drive Letter: "+Win32_LogicalDiskToPartition.getDriveLetter(currentPartition));
			}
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