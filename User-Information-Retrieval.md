This page showcases how to utilize the `User` class to gather current User information within your Java application.

Take a look at the following code:

```java
import com.ferrumx.system.currentuser.User;

public class UserTest {
	public static void main(String[] args) {
		System.out.println(User.getUsername());
		System.out.println(User.getDirectory());
		System.out.println(User.getHome());
	}
}
```

Refer to [User Class](https://egg-03.github.io/FerrumX-Documentation/com/ferrumx/system/currentuser/User.html) for information about the classes and the functions.