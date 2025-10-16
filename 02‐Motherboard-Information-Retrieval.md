This page showcases how to utilize the `Win32_Baseboard` class to gather Motherboard information within your Java application.

Take a look at the following code:

### PART 1: BIOS Retrieval
```java
package io.github.eggy03.ferrumx.example.mainboard;

import lombok.extern.slf4j.Slf4j;
import io.github.eggy03.ferrumx.core.entity.mainboard.Bios;
import io.github.eggy03.ferrumx.core.service.mainboard.BiosService;

import java.util.List;

/**
 * Example class demonstrating how to fetch and display BIOS information
 * using {@link BiosService}.
 * <p>
 * This class executes a CIM query to retrieve BIOS details of the system
 * and logs the JSON representation of each {@link Bios} object.
 * </p>
 * Individual attributes of each BIOS entry can be accessed via
 * the getter methods of the {@link Bios} class.
 */
@Slf4j
public class BiosExample {

    public static void main(String[] args) {

        List<Bios> biosList = new BiosService().get();
        biosList.forEach(bios -> log.info("Bios : \n{}", bios));

        // individual fields are accessible via getter methods

    }
}
```

### PART 2: Mainboard Retrieval
```java
package io.github.eggy03.ferrumx.example.mainboard;

import lombok.extern.slf4j.Slf4j;
import io.github.eggy03.ferrumx.core.entity.mainboard.Mainboard;
import io.github.eggy03.ferrumx.core.service.mainboard.MainboardService;

import java.util.Optional;

/**
 * Example class demonstrating how to fetch and display mainboard information
 * using {@link MainboardService}.
 * <p>
 * This class shows both approaches for handling the {@link Optional} result:
 * </p>
 * <ul>
 *     <li>Using {@link Optional#ifPresent} to safely access the value.</li>
 *     <li>Using {@link Optional#orElseThrow} to directly get the value or throw
 *         a {@link java.util.NoSuchElementException} if not present.</li>
 * </ul>
 * The JSON representation of the {@link Mainboard} object is logged,
 * and individual attributes can be accessed via the getter methods.
 */
@Slf4j
public class MainboardExample {

    public static void main(String[] args) {

        // with Optional
        Optional<Mainboard> optionalMainboard = new MainboardService().get();
        optionalMainboard.ifPresent(mainboard -> log.info("Mainboard: \n{}", mainboard));

        // without Optional
        Mainboard mainboard = new MainboardService().get().orElseThrow(); // will throw NoSuchElementException if not present
        log.info("Mainboard: \n{}", mainboard);

        // individual fields are accessible via getter methods

    }
}
```

### PART 3: Mainboard Port Retrieval
```java
package io.github.eggy03.ferrumx.example.mainboard;

import lombok.extern.slf4j.Slf4j;
import io.github.eggy03.ferrumx.core.entity.mainboard.MainboardPort;
import io.github.eggy03.ferrumx.core.service.mainboard.MainboardPortService;

import java.util.List;

/**
 * Example class demonstrating how to fetch and display mainboard port information
 * using {@link MainboardPortService}.
 * <p>
 * This class fetches a list of {@link MainboardPort} objects and logs their
 * JSON representation.
 * </p>
 * Individual attributes of each {@link MainboardPort} object can be accessed
 * via their getter methods.
 */
@Slf4j
public class MainboardPortExample {

    public static void main(String[] args) {

        List<MainboardPort> mainboardPorts = new MainboardPortService().get();
        mainboardPorts.forEach(port -> log.info("Port : \n{}", port));

        // individual fields are accessible via getter methods

    }
}
```