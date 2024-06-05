# The animote cog
# NOTICE: Currently this cog will not work with Red Discord Bot
This cog gives users who do not have nitro to send animated emotes! An interesting fact is that any discord server that your bot is in also provides the ability to use that server's emotes and animated emotes.

## How does this work?
When the cog is loaded the bot looks for any message starting with and ending with":"(e.g. `:joy:`) search list of emotes it can retrieve. Then the bot will delete the original message and send the emote using a webhook. The webhook will have the original username and avatar from the user trying to send emotes that they do not have access to. That being said this cog will conflict with nitro users if the same name of an emote comes from a server that the is not in, the bot will delete and send a webhook message since there's no check if the user has nitro.

## Want to improve this cog?
Open a pull request with your changes to be reviewed.