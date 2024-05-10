This page showcases how to utilize the `Win32_VideoController` class to gather GPU information within your Java application.

Take a look at the following code:

```java
import java.io.IOException;
import java.util.List;
import java.util.Map;

import com.ferrumx.system.hardware.Win32_VideoController;

public class VideoControllerTest {

	public static void main(String[] args) throws IOException, IndexOutOfBoundsException {
		List<String> gpuIDs = Win32_VideoController.getGPUID();
		Map<String, String> currentGPU;
		
		System.out.println(gpuIDs);
		
		for(String currentID : gpuIDs) {
			currentGPU = Win32_VideoController.getGPU(currentID);
			for(Map.Entry<String, String> entry: currentGPU.entrySet())
				System.out.println(entry.getKey()+": "+entry.getValue());
		}
	}
}
```

The `Win32_VideoController` class has two functions:
1. [getGPU(String gpuID)](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_VideoController.html#getGPU)
2. [getGPUID()](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_VideoController.html#getGPUID())

`getGPUID()` fetches a list of all GPUs installed in your system while `getGPU` iterates through all these IDs and fetches properties for each of those IDs

To learn more, check out [Win32_VideoController](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_VideoController.html)