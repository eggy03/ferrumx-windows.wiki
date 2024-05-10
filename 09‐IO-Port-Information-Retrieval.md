This page showcases how to utilize the `Win32_PortConnector` class to gather I/O Port information within your Java application.

Take a look at the following code:

```java
import java.io.IOException;
import java.util.List;
import java.util.Map;

import com.ferrumx.system.hardware.Win32_PortConnector;

public class IOPortTest {

	public static void main(String[] args) throws IOException, IndexOutOfBoundsException {
		List<String> portID = Win32_PortConnector.getBaseboardPortID();
		Map<String, String> ports = null;
		
		for(String id:portID) {
			ports = Win32_PortConnector.getBaseboardPorts(id);
			for(Map.Entry<String, String> port: ports.entrySet())
				System.out.println(port.getKey()+": "+port.getValue());
			System.out.println();
		}	
	}

}
```

The `Win32_PortConnector` class has two functions:
1. [getBaseboardPortID](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_PortConnector.html#getBaseboardPortID())()
2. [getBaseboardPorts](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_PortConnector.html#getBaseboardPorts(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) portID)

`getBaseboardPortID()` fetches a list of all physical port IDs found in your motherboard while `getBaseboardPorts(String portID)` iterates through all these IDs and fetches properties for each of those IDs

To learn more, check out [Win32_PortConnector](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_PortConnector.html)