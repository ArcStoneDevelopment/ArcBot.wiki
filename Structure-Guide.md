# Code Structure

### Syntax
Throughout all of ArcBot, standard **Java** syntax is used (Not C++). Your code should be written in the following way:

```java
/**
 * JavaDoc comments are required on all methods. (Public and Private)
 * You don't have to be excessive, but commenting should be detailed and 
 * explain all that the method does.
 */
public static void main(String[] args) {
    try {
        bot.build();
    } catch(Exception e) {
        e.printStackTrace();
    }
}
```

### Logging
ArcBot's `LoggerFrame` framework has been designed to unify logging across the bot. Make sure that you are invoking proper logger methods for any actions you add, and that you correct the logging statements for any actions you change. Unless the action is a developing-stage action, we would like logs to be at least `FILE` logger policy (if not `DISCORD` policy). Please read the javadoc comments for the logging system to make sure you know what you are doing with this framework.

### Responses
Responses are very important in any discord bot. We recommend that all responses be done through the `ResponseFrame` framework. This means sending proper arguments to the builder and using the proper `ResponseType` to ensure the EmbedMessage has the proper color and formatting. If you **have** to send embeds straight from your own method, please use the proper formatting for the embed (see the `ResponseFrame` documentation for which formatting conventions are used there).

### Functions
Functions are also crucial to the special nature of this discord bot. If you are going to add functions, make sure that you properly implement all the necessary pieces:
 - Add the function to the `Frame.FunctionFrame.FunctionType` enum.
 - Create a package specifically for the Function
 - Have a function object that extends `Frame.FunctionFrame.FunctionCore`
 - Have the proper `FunctionStatus` enum.
 - Add ArrayLists to handle the function objects in various status to the `Server` class. This should come also with proper methods for accessing, adding, moving and removing these functions.
 - A proper private message handler to coordinate propagation of the Function object.
 - Proper command(s) for staff to handle the function objects through discord.

Please make sure that you are not creating functions that are unecessarily complex for the end user. We try to keep this bot as clean and concise as possible for our users. The private message system should have a conversational feel and should be very straight forward.

# Language Preferences
The ArcBot design team has kept the JVM in mind when building ArcBot. Any languages used in this project are expected to run on the Java 9 JVM. Kotlin set to Java 8 is compatible with the Java 9 JVM. Do not add any other languages to this project without consultation of the head project designer. Use of Kotlin vs Java has been chosen in particular packages of the bot to allow for the easiest most concise syntax to achieve the desired end.

When editing/adding code to the project, it is important to recognize that language decisions are expected to be maintained throughout the entire package. If a package contains files written in multiple languages, it will not be accepted through a Pull Request. If a package has been written in one language, do NOT change that language.