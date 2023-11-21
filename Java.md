### History and LTS timeline
https://en.wikipedia.org/wiki/Java_version_history


### Fun/Subtle facts:

### Inconsistent numeric presentation of Day in week
https://github.com/openjdk/loom/blob/master/src/java.base/share/classes/java/time/DayOfWeek.java#L167
https://github.com/openjdk/loom/blob/master/src/java.base/share/classes/java/util/Calendar.java#L597
```
public class DayOfWeekExample {
    public static void main(String[] args) {
        System.out.println("Numerical value of MONDAY: " + java.time.DayOfWeek.MONDAY.getValue());// 1
        System.out.println("Numerical value of MONDAY: " + java.util.Calendar.MONDAY);// 2
    }
}
```

### The first arg is a regexp
https://github.com/openjdk/loom/blob/master/src/java.base/share/classes/java/lang/String.java#L144
```
    public String replaceAll(String regex, String replacement) {
        return Pattern.compile(regex).matcher(this).replaceAll(replacement);
    }
```
