# Switching Views

In the update method of the view you are working in, return the index of the view you want to switch to.

__Example:__ Board.java which extends View

```java
@Override
public Game.viewIndexes update() {
    //Don't switch off board by default
    return Game.viewIndexes.BOARD;
}
```

This code will continue to render Board. Here is an example switching to the Card Selector View

__Example:__
```java
@Override
public Game.viewIndexes update() {
    //Switch to Card Select screen on next render
    return Game.viewIndexes.CARD_SELECT;
}
```

The viewIndexes are stored in the Game class in an enum.