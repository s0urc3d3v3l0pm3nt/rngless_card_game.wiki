Subclasses of the Card superclass have to OVERRIDE the init method in card and call the super method.
Example:
```java
public class IAmACard extends Card {
    @Override
    public void init(int... arg) { //int... means a variable length list of arguments
        super.init(arg);
        myArg = arg[5]; //The arg index depends on what kinds of args the parent class needs + 1.
    }
}
```