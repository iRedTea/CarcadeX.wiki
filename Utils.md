# MaterialUtils
<p>Contains several methods for working with Material</p>

`getMaterialFromString(String)` - Returns the material with the specified name or Material.AIR

`remove(Inventory inventory, Material type, int n)` - Removes n items of Material from inventory

`count(Inventory inventory, Material type)` - Count of items with type 'type' in inventory


# NumUtils
<p>Utils for parsing time from string</p>

`formatDurationTicks(long)` - Time in ticks to string in format hours:minutes:seconds

`ticksFromString, millisFromString, secondsFromString, minutesFromString, hoursFromString, daysFromString`</br>
All these functions convert a string to time.</br>

<b>Format of string</b>
     <ul>
       <li><b><i>none</i></b> - ticks (one second = 20 ticks)</li>
       <li><b>s</b> - seconds</li>
       <li><b>m</b> - minutes</li>
      <li><b>h</b> - hours</li>
       <li><b>d</b> - days</li>
     </ul>
<p>For example: "20 1s 2h"</p>

# PlayerUtils

`uuidByName(String)` - Returns uuid of player by name

<h3>RunnableX</h3>
Simplified syntax for BukkitRunnable</br>
For example:

```java
((RunnableX)() -> System.out.println("test")).runTask(plugin);
```

# MD5ColorUtils

`translateHexColorCodes(String)` - translates hex and legacy colors

<h3>UUIDSerializer</h3>
Serializer of UUID for kotlinx.serialization


```kotlin
@Serializable
data class RentalRecord(
    val tag: String,
    @Serializable(with = UUIDSerializer::class)
    val renter: UUID)
```
