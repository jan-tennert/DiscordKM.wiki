As you saw in [Getting Started](https://github.com/jan-tennert/DiscordKM/wiki/) you can 
easily listen for an event with client.on:

```kotlin
client.on<MessageCreateEvent> { //this = the event
    if(message.author.id == client.selfUser.id) return@on //returns if the author is the bot
    message.channel.send("Received message: ${message.content}")    
}
```

You can also use a predicate to filter the event:

```kotlin
client.on<MessageCreateEvent>(predicate = { it.message.author.id != client.selfUser.id }) {
    message.channel.send("Received message: ${message.content}")    
}
```

You can also wait for an event if you need so:

```kotlin
val event = client.awaitEvent<MessageCreateEvent> { //optional predicate
    it.message.content.startsWith("!test")
}
println(event.message.content)
```