# Introduction
This guide will show you how to extend the functionality of this library by adding your own services.
You’ll learn how to extract information for WMI classes that are not implemented in the library.

For demonstration, we will implement the [Win32_Printer class](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-printer).

> [!NOTE]
> The examples use _Lombok_ to reduce boilerplate code

## Step 1 - Define an Enum containing the Powershell query (Optional)
All pre-defined queries in this library are declared in an Enum.
For your custom queries, define a similar enum with constants that store your PowerShell command.

You may skip this step and directly provide the query in the service class you write.
```java

@RequiredArgsConstructor
@Getter
public enum CustomCimQuery {

    WIN32_PRINTER("Get-CimInstance Win32_Printer | Select-Object * | ConvertTo-Json");

    private final String query;
}
```
> [!IMPORTANT]
> Always use the `ConvertTo-Json` cmdlet in your query so that you can use the library's pre-defined mapper class to automatically map your Powershell response to entities

## Step 2 - Create an Entity class
This entity class will have fields which correspond to the properties of the [Win32_Printer class](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-printer) you want to extract

```java
@Value
@Builder(toBuilder = true)
public class Printer {

    @SerializedName("Name")
    String name;

    @SerializedName("DriverName")
    String driverName;

    @SerializedName("PortName")
    String portName;

    @SerializedName("Default")
    Boolean isDefault;

    @Override
    public String toString() {
        return new GsonBuilder().setPrettyPrinting().create().toJson(this);
    }
}
```

> [!IMPORTANT]
> Use `@SerializedName` from Gson to map JSON properties to fields. The names should match those in the official WMI documentation. If your field names already match, this annotation is optional.

> You may optionally override the `toString()` method to use GSON pretty-printing.

## Step 3 - Create your Service class
You now need a service to execute the PowerShell query and map results to your entity.

Choose one of the provided interfaces:
* `CommonServiceInterface<T>` → for multiple results (`List<T>`)
* `OptionalCommonServiceInterface<T>` → for single results (`Optional<T>`)

For our example, since a system may have multiple printers, we’ll use `CommonServiceInterface<T>`.

```java
public class PrinterService implements CommonServiceInterface<Printer> {

    /**
     * Retrieves a list of printers connected to the system.
     * <p>
     * Each invocation creates and uses a short-lived PowerShell session internally.
     * </p>
     *
     * @return a list of {@link Printer} objects representing connected printers.
     *         Returns an empty list if no printers are detected.
     */
    @Override
    public List<Printer> get() {
        PowerShellResponse response = PowerShell.executeSingleCommand(CustomCimQuery.PRINTER_QUERY.getQuery());
        return MapperUtil.mapToList(response.getCommandOutput(), Printer.class);
    }

    /**
     * Retrieves a list of printers connected to the system using the caller's
     * {@link PowerShell} session.
     *
     * @param powerShell an existing PowerShell session managed by the caller
     * @return a list of {@link Printer} objects representing connected printers.
     *         Returns an empty list if no printers are detected.
     */
    @Override
    public List<Printer> get(PowerShell powerShell) {
        PowerShellResponse response = powerShell.executeCommand(CustomCimQuery.PRINTER_QUERY.getQuery());
        return MapperUtil.mapToList(response.getCommandOutput(), Printer.class);
    }
}
```
_**Here is an example of how to use `OptionalCommonServiceInterface<T>`**_

If your query returns a single item, such as the mainboard information:
```java
public class MainboardService implements OptionalCommonServiceInterface<Mainboard> {

    /**
     * Retrieves an {@link Optional} containing the system's mainboard information.
     * <p>
     * Each invocation creates and uses a short-lived PowerShell session internally.
     * </p>
     *
     * @return an {@link Optional} of {@link Mainboard} representing the system's mainboard.
     *
     */
    @Override
    public Optional<Mainboard> get() {
        PowerShellResponse response = PowerShell.executeSingleCommand(CimQuery.MAINBOARD_QUERY.getQuery());
        return MapperUtil.mapToObject(response.getCommandOutput(), Mainboard.class);
    }

    /**
     * Retrieves an {@link Optional} containing the system's mainboard information
     * using the caller's {@link PowerShell} session.
     *
     * @param powerShell an existing PowerShell session managed by the caller
     * @return an {@link Optional} of {@link Mainboard} representing the system's mainboard.
     *
     */
    @Override
    public Optional<Mainboard> get(PowerShell powerShell) {
        PowerShellResponse response = powerShell.executeCommand(CimQuery.MAINBOARD_QUERY.getQuery());
        return MapperUtil.mapToObject(response.getCommandOutput(), Mainboard.class);
    }
}
```
> [!IMPORTANT]
> All examples make use of the `MapperUtil` class, which handles PowerShell JSON deserialization safely.
We encourage you to use this utility in your own services as well.

## Step 4 - Using your service
```java
public class Demo {
    public static void main(String[] args) {
        PrinterService printerService = new PrinterService();

        // Quick one-off query
        List<Printer> printers = printerService.get();
        printers.forEach(System.out::println);

        // Or reuse a PowerShell session for multiple queries
        try (PowerShell session = PowerShell.openSession()) {
            List<Printer> printers2 = printerService.get(session);
            printers2.forEach(System.out::println);
        }
    }
}
```