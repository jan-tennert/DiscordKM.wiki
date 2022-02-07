# Slash Commands

You can register slash commands on the guild entity and the client entity.

***Note you shouldn't register your commands on every startup. You can build a wrapper around that and only update them when needed.***

```kotlin
val commandHolder = //client or guild
commandHolder.commands.createChatInputCommand {
    name = "command"
    description = "A slash command!"

    options {
        string(name = "message", description = "The message (:", required = true, autocomplete = true) //you can also add choices
        user(name = "user", description = "The user", required = true)
    }

    onAutoComplete<String>(optionName = "message") { //this also works on client.on<AutoCompleteEvent>(predicate = { it.optionName == "message" && it.commandName == "command })
        interaction.replyChoices("Hello" to "hello", "Hi" to "hi")
    }

    onCommand<SlashCommandEvent> { //this also works on client.on<SlashCommandEvent>(predicate = { it.commandName == "command" })
        val user: UserCacheEntry by options
        val message: String by options
        interaction.reply("Hello ${user.name}! You said: $message")
    }
}
```

# Context Menu Commands

Context menu commands are registered similar to slash commands. Just use 
```kotlin
commandHolder.createUserCommand {
    name = "Get Avatar Url"

    onCommand<MessageCommandEvent> {
        interaction.reply("Url: ${targetUser.avatarUrl}")
    }
}
commandHolder.createMessageCommand {
    name = "Get Message Content"
    
    onCommand<MessageCommandEvent> {
        interaction.reply("Content: ${targetMessage.content}")
    }
}
```