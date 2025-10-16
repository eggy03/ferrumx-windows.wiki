This page showcases how to utilize the `Win32_NetworkAdapter` and `Win32_NetworkAdapterConfiguration` classes to gather Network information within your Java application.

Take a look at the following code:

### A- Network Adapter Information Retrieval
```java
package io.github.eggy03.ferrumx.example.network;

import lombok.extern.slf4j.Slf4j;
import io.github.eggy03.ferrumx.core.entity.network.NetworkAdapter;
import io.github.eggy03.ferrumx.core.service.network.NetworkAdapterService;

import java.util.List;

/**
 * Example class demonstrating how to fetch and display network adapter information
 * using {@link NetworkAdapterService}.
 * <p>
 * This class retrieves a list of {@link NetworkAdapter} objects and logs their JSON
 * representation.
 * </p>
 * Individual attributes of each {@link NetworkAdapter} object can be accessed
 * via their getter methods.
 */
@Slf4j
public class NetworkAdapterExample {

    public static void main(String[] args) {

        List<NetworkAdapter> networkAdapters = new NetworkAdapterService().get();
        networkAdapters.forEach(adapter -> log.info("Network Adapter: \n{}", adapter));

        // individual fields are accessible via getter methods
    }
}
```

### B- Network Adapter Configuration Information Retrieval
```java
package io.github.eggy03.ferrumx.example.network;

import lombok.extern.slf4j.Slf4j;
import io.github.eggy03.ferrumx.core.entity.network.NetworkAdapterConfiguration;
import io.github.eggy03.ferrumx.core.service.network.NetworkAdapterConfigurationService;

import java.util.List;

/**
 * Example class demonstrating how to fetch and display network adapter configuration
 * information using {@link NetworkAdapterConfigurationService}.
 * <p>
 * This class retrieves a list of {@link NetworkAdapterConfiguration} objects and logs
 * their JSON representation.
 * </p>
 * Individual attributes of each {@link NetworkAdapterConfiguration} object can be accessed
 * via their getter methods.
 */
@Slf4j
public class NetworkAdapterConfigExample {

    public static void main(String[] args) {

        List<NetworkAdapterConfiguration> configurationList = new NetworkAdapterConfigurationService().get();
        configurationList.forEach(config -> log.info("Network Adapter Configuration: \n{}", config));

        // individual fields are accessible via getter methods
    }
}
```