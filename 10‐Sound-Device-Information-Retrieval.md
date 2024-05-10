This page showcases how to utilize the `Win32_SoundDevice` class to gather Audio information within your Java application.

Take a look at the following code:

```java
import java.io.IOException;
import java.util.List;
import java.util.Map;

import com.ferrumx.system.hardware.Win32_SoundDevice;

public class SoundDeviceTest {

	public static void main(String[] args) throws IOException, IndexOutOfBoundsException {
		List<String> deviceIDs = Win32_SoundDevice.getSoundDeviceID();
		Map<String, String> currentAudio;
		
		System.out.println(deviceIDs);
		
		for(String currentID : deviceIDs) {
			currentAudio = Win32_SoundDevice.getCurrentAudioDevice(currentID);
			for(Map.Entry<String, String> entry: currentAudio.entrySet())
				System.out.println(entry.getKey()+": "+entry.getValue());
			System.out.println();
	    }
	}
}
```

The `Win32_SoundDevice` class has two functions:
1. [getSoundDeviceID](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_SoundDevice.html#getSoundDeviceID())()
2. [getCurrentAudioDevice](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_SoundDevice.html#getCurrentAudioDevice(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) deviceID)

`getSoundDeviceID()` fetches a list of all physical audio driver IDs found in your system while `getCurrentAudioDevice(String deviceID)` iterates through all these IDs and fetches properties for each of those audio driver IDs

To learn more, check out [Win32_SoundDevice](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/hardware/Win32_SoundDevice.html)