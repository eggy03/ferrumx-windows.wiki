This page showcases how to utilize the `Win32_DiskDrive`, `Win32_DiskDriveToDiskPartition` and `Win32_LogicalDiskToPartition` classes to gather Disk information within your Java application.

Take a look at the following code:

```java
import java.io.IOException;
import java.util.List;
import java.util.Map;

import com.ferrumx.system.hardware.Win32_DiskDrive;
import com.ferrumx.system.associatedclasses.Win32_DiskDriveToDiskPartition;
import com.ferrumx.system.associatedclasses.Win32_LogicalDiskToPartition;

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

The `Win32_DiskDrive` class has two functions:
1. [getDriveID](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_DiskDrive.html#getDriveID())()
2. [getDrive](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_DiskDrive.html#getDrive(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) driveID)

The `Win32_DiskDriveToDiskPartition` class has one function:
1. [getPartitionList](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/operating_system/Win32_DiskDriveToDiskPartition.html#getPartitionList(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) driveID)

The `Win32_LogicalDiskToPartition` class has one function:
1. [getDriveLetter](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/operating_system/Win32_LogicalDiskToPartition.html#getDriveLetter(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) partitionID)


* `getDriveID()` fetches the IDs of all the storage devices connected to your system (except the network drives).
* for each driveID, `getDrive(String driveID)` fetches the properties of the current driveID passed as a parameter.
* the driveID is also passed as a parameter to `getPartitionList(String driveID)` which fetches a list of partitionID s for the selected driveID.
* the partitionID is then passed as a parameter to `getDriveLetter(String partitionID)` which assigns drive letters to the partition.

To learn more, check out [Win32_DiskDrive](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_DiskDrive.html), [Win32_DiskDriveToDiskPartition](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/operating_system/Win32_DiskDriveToDiskPartition.html) and [Win32_LogicalDiskToPartition](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/operating_system/Win32_LogicalDiskToPartition.html)