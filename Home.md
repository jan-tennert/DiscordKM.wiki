# Installation:

Click on one of these versions to install the corresponding package:

- DiscordKM (core) [![Maven Central](https://img.shields.io/maven-central/v/io.github.jan-tennert.discordkm/DiscordKM)](https://search.maven.org/artifact/io.github.jan-tennert.discordkm/DiscordKM) ![JVM](https://img.shields.io/badge/-jvm-brightgreen) ![JS](https://img.shields.io/badge/-js-ffd900)
- DiscordKM-Lavalink [![Maven Central](https://img.shields.io/maven-central/v/io.github.jan-tennert.discordkm/DiscordKM)](https://search.maven.org/artifact/io.github.jan-tennert.discordkm/DiscordKM-Lavalink) ![JVM](https://img.shields.io/badge/-jvm-brightgreen) ![JS](https://img.shields.io/badge/-js-ffd900)
- DiscordKM-Http-Interactions [![Maven Central](https://img.shields.io/maven-central/v/io.github.jan-tennert.discordkm/DiscordKM)](https://search.maven.org/artifact/io.github.jan-tennert.discordkm/DiscordKM-Http-Interactions) ![JVM](https://img.shields.io/badge/-jvm-brightgreen)

**Note that you can specify the target by adding js or jvm to the end of the artifact id.**

# Getting Started

```kotlin
suspend fun main() {
    val client = buildClient("TOKEN") {
        intents = mutableSetOf( //set intents
            Intent.GUILD_MEMBERS,
            Intent.GUILD_PRESENCES,
            Intent.GUILD_WEBHOOKS,
            Intent.GUILD_MESSAGE_TYPING,
            Intent.DIRECT_MESSAGE_TYPING,
            Intent.GUILDS
        )

        logging {
            level = Logger.Level.WARN //set logger level if you don't want to see all the logs
        }
        reconnectDelay = 10.seconds
        enabledCache -= CacheFlag.VOICE_STATES //remove caches you don't need
    }

    client.on<MessageCreateEvent> {
        println("Received message: ${message.content}")
    }

    //slash commands:
    client.on<ReadyEvent> {
        client.commands.createChatInputCommand {
            name = "test"
            description = "This is a chat input command!"

            options {
                string(name = "option1", description = "This is a string option", required = true) {
                    choice("choice1", "choice1")
                }
                user("option2", "This is a user option", required = true)
            }
        }
    }

    client.on<SlashCommandEvent>(predicate = { it.commandName == "test" }) {
        interaction.reply("String Option: ${options["option1"].string}. User Name: ${options["option2"].user.name}")
    }

    client.login()
}
```