<p>ChatHandler allows to run some action when the handled player writes something to the chat. The player's message will be canceled. After running the action, the player is no longer handled.<p>
Steps to start using ChatHandler:

1. Get an instance of the ChatHanlder class: 
```java
ChatHandler chatHandler = ChatHandler.getInstance();
```
2. Bind it to your plugin
```java
chatHandler.bind(plugin);
```
3. Start the handle player: 
```java
ChatHandler.getInstance().handle(player, (player, message) -> {
    if(message.equals("yes")) player.sendMessage("ok");
});
```
