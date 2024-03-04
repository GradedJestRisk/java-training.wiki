## Lombok

To create a constructor: `@AllArgsConstructor`

This way, a constructor `SpeakingClock (Clock clock)` is generated on-the-fly. 
```java
public class speakingClock {
    private final Clock clock;
    public void whatIsTheTime() {
        System.out.println("Time is : ", this.clock.now());
    }
}
```
