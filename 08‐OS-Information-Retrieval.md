This page showcases how to utilize the `Win32_OperatingSystem` class to gather OS information within your Java application.

Take a look at the following code:

```java
import java.io.IOException;
import java.util.List;
import java.util.Map;

import com.ferrumx.system.operating_system.Win32_OperatingSystem;

public class OSTest {

	public static void main(String[] args) throws IndexOutOfBoundsException, IOException {
		List<String> oslist;
		Map<String, String> osinfo;
		
		oslist = Win32_OperatingSystem.getOSList();	
		for(String currentOS : oslist) {
			osinfo = Win32_OperatingSystem.getOSInfo(currentOS);
			
			for(Map.Entry<String, String> entry: osinfo.entrySet())
				System.out.println(entry.getKey()+": "+entry.getValue());
		}
	}
}
```

The `Win32_OperatingSystem` class has two functions:
1. [getOSList](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/operating_system/Win32_OperatingSystem.html#getOSList())()
2. [getOSInfo](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/operating_system/Win32_OperatingSystem.html#getOSInfo(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) OSName)

`getOSList` fetches a list of all Operating Systems installed in your system while `getOSInfo` iterates through all these OS Names and fetches properties for each of those OSes.

To learn more, check out [Win32_OperatingSystem](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/operating_system/Win32_OperatingSystem.html)