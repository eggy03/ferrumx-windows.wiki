This page showcases how to utilize the `Win32_TimeZone` class to gather System Time Zone information within your Java application.

Take a look at the following code:

```java
import java.io.IOException;
import java.util.Map;

import com.ferrumx.system.operating_system.Win32_TimeZone;


public class TimeZoneTest {

	public static void main(String[] args) throws IOException, IndexOutOfBoundsException {
		Map<String, String> currentTimeZone = Win32_TimeZone.getOSTimeZone();
		
			for(Map.Entry<String, String> entry: currentTimeZone.entrySet())
				System.out.println(entry.getKey()+": "+entry.getValue());
			System.out.println();
	    }
	}
```

The `Win32_TimeZone` class has one function:
1. [getOSTimeZone()](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/operating_system/Win32_TimeZone.html#getOSTimeZone())

`getOSTimeZone()` fetches few properties about the System TimeZone in the form of a Map, which you can iterate to get all the properties and their values.

To learn more, check out [Win32_TimeZone](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/operating_system/Win32_TimeZone.html)