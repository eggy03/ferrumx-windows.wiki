# v1 to v3
## Information about v2 and v3
### About v2 Pre-release

The **2.x** versions (`v2.0.0`–`v2.2.0`) served as **pre-releases** that introduced the new service-layered architecture.

- **`v2.0.0`** was a complete rewrite of the project. See [v2.0.0 pre-release notes](https://github.com/eggy03/ferrumx-windows/releases/tag/v2.0.0)
- **`v2.1.0`** and **`v2.2.0`** built upon that foundation with architectural enhancements and breaking changes.
- Each 2.x pre-release was **incompatible** with the others.
- For details about these breaking changes, see the release notes linked at the end of this document.

These versions are made publicly available but will **no longer be supported** after the release of **`v3.0.0`**.

### About v3
**`v3.0.0`** is the stable release that is built upon the 2.x architecture.  
It introduces new MSFT classes and re-introduces several entities from **`v1.3.7`** that were not present in the 2.x series.
It also renames all of the `v2.x` classes to have a `Win32` prefix, similar to the `v1.x` naming convention.

### Migration guide info

- Users on **`v1.3.7`** should **upgrade directly to `v3.0.0`**.
- The migration guide for migrating to **`v1.3.7` to `v3.0.0`** will be available below
- No migration guide will be provided for migrating to **`v2.x` to `v3.0.0`**. However, you can check the release notes
at the [Releases Page](https://github.com/eggy03/ferrumx-windows/releases) or towards the end of this readme to see what changes have been made from `v2` to `v3`.

### Release Changelogs

- Changes from **`v1.3.7` to`v2.0.0`**: [Pull Request #20](https://github.com/eggy03/ferrumx-windows/pull/20)
- Changes from **`v2.0.0` to `v2.0.1`**: [Release Notes for v2.0.1](https://github.com/eggy03/ferrumx-windows/releases/v2.0.1)
- Changes from **`v2.0.1` to `v2.1.0`**: [Release Notes for v2.1.0](https://github.com/eggy03/ferrumx-windows/releases/v2.1.0)
- Changes from **`v2.1.0` to `v2.2.0`**: [Release Notes for v2.2.0](https://github.com/eggy03/ferrumx-windows/releases/v2.2.0)
- Changes from **`v2.2.0` to `v3.0.0`**: [Pull Request #23](https://github.com/eggy03/ferrumx-windows/pull/23)


## Migration from v1 to v3

### JDK Version Note
v1 required JDK21+. With the release of v3, JDK8 is the minimum requirement.

### Dependency Installation
With v3, the groupId has changed from `io.github.egg-03` in v1 to `io.github.eggy03` in v3 and the artifactId has changed from `ferrum-x` in v1 to `ferrumx-windows` in v3

```xml
<dependency>
    <groupId>io.github.eggy03</groupId>
    <artifactId>ferrumx-windows</artifactId>
    <version>X.Y.Z</version>
</dependency>
```

Replace `X.Y.Z` with the latest version [![Maven Central Version](https://img.shields.io/maven-central/v/io.github.eggy03/ferrumx-windows)](https://central.sonatype.com/artifact/io.github.eggy03/ferrumx-windows)

### Additional Resources
The migration guide does not include every single detail and does focus on all the new features introduced, such as the [MSFT Classes](https://eggy03.github.io/ferrumx-windows-documentation/io/github/eggy03/ferrumx/windows/mapping/network/package-summary.html) or the [Compound Entity Package](https://eggy03.github.io/ferrumx-windows-documentation/io/github/eggy03/ferrumx/windows/entity/compounded/package-summary.html)

To know more about all the changes introduced, check out the:
- [Javadocs](https://eggy03.github.io/ferrumx-windows-documentation)
- [Examples](https://github.com/eggy03/ferrumx-windows-examples)
- [Releases](https://github.com/eggy03/ferrumx-windows/releases)

### Principal Changes

Area                  | v1.3.7                                               | v3.0.0
--                    | --                                                   | --
Entity Access         | Static classes                                       | Service-based 
PowerShell Management | Implicit session per call                            | Optional persistent session
Data Model            | Map<String, String>                                  | Strongly-typed entity classes
Naming Convention     | Mixed prefixes                                       | Mixed prefixes but retains the Win32 prefix like 1.x
Exception Handling    | 4 checked exceptions                                 | No checked exceptions

1) Entity Access

v1.3.7
```java
List<String> monitorIdList = Win32_DesktopMonitor.getMonitorID();
Map<String, String> monitorMap = Win32_DesktopMonitor.getMonitorProperties(monitorId);
```

v3.0.0
```java
List<Win32DesktopMonitor> monitorList = new Win32DesktopMonitorService().get();
```

2) PowerShell Management

With v3, PowerShell session invocations are powered by [the jPowerShell library](https://github.com/profesorfalken/jPowerShell). Each service in `ferrumx-windows` allows you to use either a self-managed session or an auto-managed session.

- Auto-Managed Session
```java
new Win32DesktopMonitorService().get();
```
The get method automatically manages the session with default configurations so you don't have to

- Self-Managed Session
All services in `ferrumx-windows` also have a `get(PowerShell)` function that accepts your managed PowerShell session as a parameter. It is your responsibility to create and close the session after the task associated with the session is over, in order to avoid resource leaks.
You can create your own session, either in a try-with-resources block (jPowerShell PowerShell sessions implement Auto-Closeable)
or manually open and close the session.

```java
try(PowerShell shell = PowerShell.openSession()){
   new Win32DesktopMonitorService().get(shell);
}
```


