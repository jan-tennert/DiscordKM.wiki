Message Components like Buttons and Selection Menus are pretty useful. You can easily use them in DiscordKM.
When you create a message like in interaction.reply or channel.send just create a new actionRow and pass in a button or a selection menu

```kotlin
interaction.reply {
    content = "Message" //sadly you still need something different than components to be able to send a message

    actionRow {
        selectionMenu(
            customId = "select", //id to identify the component in the event. You can theoretically just create a random sequence of characters with the size 100
            options = {
                option(label = "option1", value =  "option1", default = true) //Set this as the default option
                option(label = "option2", value = "option2", description = "This is a select option description") //You can also set a description
                option(label = "option3", value = "option3", emoji = Emoji.fromEmoji("🔥")) //You can also set an emoji
                //The value is used for identifying the option in the event because you may have long sentences as the labels
            }
        ) {
            interaction.reply("Selected values: $selectedOptions")
        }
    }

    actionRow {
        dangerButton(customId = "id", label = "label", emoji = Emoji.fromEmoji("🔥")) {
            interaction.reply("Danger Button Clicked!")
        }
        successButton(customId = "id", label = "label", emoji = Emoji.fromEmoji("🔥")) {
            interaction.reply("Success Button Clicked!")
        }
    }
}
```

You can also use this:

```kotlin
interaction.reply {
    content = "Message" //sadly you still need something different than components to be able to send a message
    
    actionRows {
        row {
            selectionMenu(
                customId = "select", //id to identify the component in the event. You can theoretically just create a random sequence of characters with the size 100
                options = {
                    option(label = "option1", value =  "option1", default = true) //Set this as the default option
                    option(label = "option2", value = "option2", description = "This is a select option description") //You can also set a description
                    option(label = "option3", value = "option3", emoji = Emoji.fromEmoji("🔥")) //You can also set an emoji
                    //The value is used for identifying the option in the event because you may have long sentences as the labels
                }
            ) {
                interaction.reply("Selected values: $selectedOptions")
            }
        }
        
        row {
            dangerButton(customId = "id", label = "label", emoji = Emoji.fromEmoji("🔥")) {
                interaction.reply("Danger Button Clicked!")
            }
            successButton(customId = "id2", label = "label", emoji = Emoji.fromEmoji("🔥")) {
                interaction.reply("Success Button Clicked!")
            }
        }
    }
}
```

This will look like this: \
![](https://i.imgur.com/vgQdyGk.gif)