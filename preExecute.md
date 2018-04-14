# preExecute
Cmds4d4j allows you to execute a certain method before each command in 2 different ways.

## preExecute Before All Commands

```java
CommandManager manager = new CommandManager(client, package, prefix) {
  @Override
  public void preExecute(Command command) {
    System.out.println("Print before executing - " + command.getKeyword());
  }
};
```

```java
public class PingPongCommand extends Command {
  
  @Override
  public void execute(MessageReceivedEvent event) {
    System.out.println("Executing - " + this.getKeyword());
  }

  public PingPongCommand() {
    super("ping", "Test", "Ping-Pong command", "ping");
  }
```

After using the above command console output will be like the following:
```
Print before executing - ping
Executing - ping
```

You can ignore preExecute method by setting preExecute variable in command to false.

```java
public PingPongCommand() {
  super("ping", "Test", "Ping-Pong command", "ping", false);
}
```

Now when you use the ping command console output will be like the following:
```
Executing - ping
```

## preExecute Method Unique To Each Command

There is also a preExecute method unique to each command. This method executes before the preExecute method set inside CommandManager. Simply override preExecute method inside Command.

```java
public class PingPongCommand extends Command {
  
  @Override
  public void execute(MessageReceivedEvent event) {
    System.out.println("Executing - " + this.getKeyword());
  }

  @Override
  public void preExecute() {
    System.out.println("Execute this before all for command: " + this.getKeyword());
  }

  public PingPongCommand() {
    super("ping", "Test", "Ping-Pong command", "ping");
  }
```

Console output will be like the following after using the command above:
```
Execute this before all for command: ping
Print before executing - ping
Executing - ping
```

And as mentioned before if you set the preExecute value in the Command to false output will be like the following:
```
Execute this before all for command: ping
Executing - ping
```

## Summary
preExecute feature allows you to avoid repeating a code piece that you will run at the beginning of the commands. For example you might want to check if the bot still has permissions that it needs before executing any command. In certain situations you might not want to run this code piece for certain commands and also you might want to run unique code piece for certain commands. preExecute feature will help you achieve this.
