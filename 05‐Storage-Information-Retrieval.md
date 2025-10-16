This page showcases how to utilize the `Win32_DiskDrive` and `Win32_DiskDriveToDiskPartition`  classes to gather Disk information within your Java application.

### A - Disk Info Retrieval
Take a look at the following code:

```java
package io.github.eggy03.ferrumx.example.storage;

import lombok.extern.slf4j.Slf4j;
import io.github.eggy03.ferrumx.core.entity.storage.DiskDrive;
import io.github.eggy03.ferrumx.core.service.storage.DiskDriveService;

import java.util.List;

/**
 * Example class demonstrating how to fetch and display disk drive information
 * using {@link DiskDriveService}.
 * <p>
 * This class retrieves a list of {@link DiskDrive} objects and logs their JSON representation.
 * Individual fields of each disk drive can be accessed via the respective getter methods.
 * </p>
 */
@Slf4j
public class DiskDriveExample {

    public static void main(String[] args) {

        List<DiskDrive> diskDrives = new DiskDriveService().get();
        diskDrives.forEach(diskDrive -> log.info("Disk Drive: \n{}", diskDrive));

        // individual fields are accessible via getter methods
    }
}
```

### B- Disk Partition Info Retrieval
```java
package io.github.eggy03.ferrumx.example.storage;

import lombok.extern.slf4j.Slf4j;
import io.github.eggy03.ferrumx.core.entity.storage.DiskPartition;
import io.github.eggy03.ferrumx.core.service.storage.DiskPartitionService;

import java.util.List;

/**
 * Example class demonstrating how to fetch and display disk partition information
 * using {@link DiskPartitionService}.
 * <p>
 * This class retrieves a list of {@link DiskPartition} objects and logs their JSON representation.
 * Individual fields of each disk partition can be accessed via the respective getter methods.
 * </p>
 */
@Slf4j
public class DiskPartitionExample {

    public static void main(String[] args) {

        List<DiskPartition> diskPartitions = new DiskPartitionService().get();
        diskPartitions.forEach(diskPartition -> log.info("Disk Partitions: \n{}", diskPartition));

        // individual fields are accessible via getter methods
    }
}
```