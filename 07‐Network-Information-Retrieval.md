This page showcases how to utilize the `Win32_NetworkAdapter`, `Win32_NetworkAdapterConfiguration` and `Win32_NetworkAdapterSetting` classes to gather Network information within your Java application.

Take a look at the following code:

```java
import java.util.List;
import java.util.Map;

import com.ferrumx.system.hardware.Win32_NetworkAdapter;
import com.ferrumx.system.networking.Win32_NetworkAdapterConfiguration;
import com.ferrumx.system.associatedclasses.Win32_NetworkAdapterSetting;

public class NetworkTest {
	public static void main(String[] args) throws Exception, IndexOutOfBoundsException {
		List<String> deviceIDs = Win32_NetworkAdapter.getDeviceIDList();
		Map<String, String> networkAdapter;
		Map<String, String> networkAdapterConfiguration;
		String index = "";
		
		System.out.println(deviceIDs);
		
		for(String currentID : deviceIDs) {
			networkAdapter = Win32_NetworkAdapter.getNetworkAdapters(currentID);
			index = Win32_NetworkAdapterSetting.getIndex(currentID);
			networkAdapterConfiguration = Win32_NetworkAdapterConfiguration.getAdapterConfiguration(index);
			for(Map.Entry<String, String> entry: networkAdapter.entrySet())
				System.out.println(entry.getKey()+": "+entry.getValue());
			System.out.println();
			for(Map.Entry<String, String> entry: networkAdapterConfiguration.entrySet())
				System.out.println(entry.getKey()+": "+entry.getValue());
			System.out.println();
		}
	}
}
```

The `Win32_NetowrkAdapter` class has two functions:
1. [getDeviceIDList](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_NetworkAdapter.html#getDeviceIDList())()
2. [getNetworkAdapters](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_NetworkAdapter.html#getNetworkAdapters(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) deviceID)

The `Win32_NetworkAdapterConfiguration` class has one function:
1. [getAdapterConfiguration](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/networking/Win32_NetworkAdapterConfiguration.html#getAdapterConfiguration(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) adapterIndex)

The `Win32_NetworkAdapterSetting` class has one function:
1. [getIndex](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/networking/Win32_NetworkAdapterSetting.html#getIndex(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) deviceID)

* `getDeviceIDList()` fetches the _**IDs**_ of all the network adapters that are active and are connected to your system. 
* for each deviceID, `getNetworkAdapters(String driveID)` fetches the properties of the current network adapter passed as a parameter.
* the driveID is also passed as a parameter to `getIndex(String driveID)` which fetches the _**adapterIndex**_ for the selected deviceID.
* the index is then passed as a parameter to `getAdapterConfiguration(String adapterIndex)` which fetches the IP, Subnet, DHCP and DNS details for a particular adapter, if it's connected to the Internet.

To learn more, check out [Win32_NetworkAdapter](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_NetworkAdapter.html), [Win32_NetworkAdapterConfiguration](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/networking/Win32_NetworkAdapterConfiguration.html) and [Win32_NetworkAdapterSetting](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/networking/Win32_NetworkAdapterSetting.html)