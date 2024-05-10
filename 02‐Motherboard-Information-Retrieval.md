This page showcases how to utilize the `Win32_Baseboard` class to gather Motherboard information within your Java application.

Take a look at the following code:

```java
import java.io.IOException;
import java.util.Map;

import com.ferrumx.system.hardware.Win32_Baseboard;

public class MotherboardTest {

	public static void main(String[] args) throws IOException, IndexOutOfBoundsException {
		
		Map<String, String> motherboard = Win32_Baseboard.getMotherboard();
		for(Map.Entry<String, String> entry: motherboard.entrySet())
			System.out.println(entry.getKey()+": "+entry.getValue());
	}

}
```

The `Win32_Motherboard` class has one function:
1. [getMotherboard](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_Baseboard.html#getMotherboard())()

`getMotherboard()` fetches few properties of your motherboard

To learn more, check out [Win32_Baseboard](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_Baseboard.html)