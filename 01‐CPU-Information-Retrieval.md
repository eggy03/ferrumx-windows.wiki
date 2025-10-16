This page showcases how to utilize the `Win32_Processor`, `Win32_CacheMemory` classes to gather CPU and CPU Cache information within your Java application.

### PART 1: CPU Info Retrieval
Take a look at the following code:

```java
package io.github.eggy03.ferrumx.example.processor;

import lombok.extern.slf4j.Slf4j;
import io.github.eggy03.ferrumx.core.entity.processor.Processor;
import io.github.eggy03.ferrumx.core.service.processor.ProcessorService;

import java.util.List;
import java.util.Optional;

/**
 * Example class demonstrating how to fetch and display processor information
 * using {@link ProcessorService}.
 * <p>
 * This class retrieves an {@link Optional} {@link Processor} object and logs its JSON
 * representation. It also shows how to access individual attributes of the processor
 * via getter methods.
 * </p>
 */
@Slf4j
public class ProcessorExample {

    public static void main (String[] args) {

        List<Processor> processorList = new ProcessorService().get();
        processorList.forEach(processor -> log.info("Processor: \n{}", processor.toString()));

        // individual fields are accessible via getter methods
        log.info("Processor Name: {}", processorList.getFirst().getName());
        log.info("Processor Manufacturer: {}", processorList.getFirst().getManufacturer());
        log.info("Processor Max Clock Speed: {} MHz", processorList.getFirst().getMaxClockSpeed());
    }
}
```

### PART 2: CPU Cache Info Retrieval
Take a look at the following code:
```java
package io.github.eggy03.ferrumx.example.processor;

import lombok.extern.slf4j.Slf4j;
import io.github.eggy03.ferrumx.core.entity.processor.ProcessorCache;
import io.github.eggy03.ferrumx.core.service.processor.ProcessorCacheService;

import java.util.List;

/**
 * Example class demonstrating how to fetch and display processor cache information
 * using {@link ProcessorCacheService}.
 * <p>
 * This class retrieves a list of {@link ProcessorCache} objects and logs their JSON
 * representation.
 * </p>
 * Individual attributes of each {@link ProcessorCache} object can be accessed
 * via their getter methods.
 */
@Slf4j
public class ProcessorCacheExample {

    public static void main(String[] args) {

        List<ProcessorCache> caches = new ProcessorCacheService().get();
        caches.forEach(cache -> log.info("Processor Cache: \n{}", cache));

        // individual fields are accessible via getter methods
    }
}
```