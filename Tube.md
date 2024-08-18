# Tube a cog originally made by [CBD-cogs](https://gitlab.com/CrunchBangDev/cbd-cogs)

Posts in a channel every time a new video is added to a YouTube channel. This cog is a YouTube Notifier for discord has been modified by me to make it work with red on newer versions.

## Why was the cog modified?

In the Tube folder in `__init__.py` the line to add/load the cog was not awaited causing the cog to not be loaded. In older versions red discord bot this would work fine. In newer versions of red discord bot the bot uses newer versions of python, requiring `await` to be needed.

# Tube Help

A YouTube subscription cog<br/><br/>Thanks to mikeshardmind(Sinbad) for the RSS cog as reference

# tube
 - Usage: `>tube`

Post when new videos are added to a YouTube channel

## tube subscribe
 - Usage: `>tube subscribe <channelYouTube> [channelDiscord=None] [publish=False]`
 - Restricted to: `ADMIN`
 - Checks: `server_only`

Subscribe a Discord channel to a YouTube channel<br/><br/>If no discord channel is specified, the current channel will be subscribed<br/><br/>Adding channels by name is not supported at this time. The YouTube channel ID for this can be found in channel links on videos.<br/><br/>For example, to subscribe to the channel Ctrl Shift Face, you would search YouTube for the name, then on one of the videos in the results copy the channel link. It should look like this:<br/>https://www.youtube.com/channel/UCKpH0CKltc73e4wh0_pgL3g<br/><br/>Now take the last part of the link as the channel ID:<br/>`>tube subscribe UCKpH0CKltc73e4wh0_pgL3g`<br/><br/>Setting the `publish` flag will cause new videos to be published to the specified channel. Using this on non-announcement channels may result in errors.

Extended Arg Info
> ### channelYouTube
> ```
> A single word, if not using slash and multiple words are necessary use a quote e.g "Hello world".
> ```
> ### channelDiscord: Optional[discord.channel.TextChannel] = None
> 
> 
>     1. Lookup by ID.
>     2. Lookup by mention.
>     3. Lookup by channel URL.
>     4. Lookup by name
> 
>     
> ### publish: Optional[bool] = False
> ```
> Can be 1, 0, true, false, t, f
> ```
## tube customize
 - Usage: `>tube customize <channelYouTube> [customMessage=False]`
 - Restricted to: `ADMIN`
 - Checks: `server_only`

Add a custom message to videos from a YouTube channel<br/><br/>You can use any keys available in the RSS object in your custom message<br/>by surrounding the key in perecent signs, e.g.:<br/>>tube customize UCKpH0CKltc73e4wh0_pgL3g "It's ya boi %author% wish a fresh vid: %title%\nWatch, like, subscribe, give monies, etc.<br/><br/>You can also remove customization by not specifying any message.

Extended Arg Info
> ### channelYouTube
> ```
> A single word, if not using slash and multiple words are necessary use a quote e.g "Hello world".
> ```
> ### customMessage: str = False
> ```
> A single word, if not using slash and multiple words are necessary use a quote e.g "Hello world".
> ```
## tube demo
 - Usage: `>tube demo`
 - Restricted to: `ADMIN`
 - Checks: `server_only`

Post the latest video from all subscriptions

## tube list
 - Usage: `>tube list`
 - Checks: `server_only`

List current subscriptions

## tube update
 - Usage: `>tube update`
 - Restricted to: `ADMIN`
 - Checks: `server_only`

Update feeds and post new videos

## tube unsubscribe
 - Usage: `>tube unsubscribe <channelYouTube> [channelDiscord=None]`
 - Restricted to: `ADMIN`
 - Checks: `server_only`

Unsubscribe a Discord channel from a YouTube channel<br/><br/>If no Discord channel is specified and the asAnnouncement flag not set to True, the subscription will be removed from all channels

Extended Arg Info
> ### channelYouTube
> ```
> A single word, if not using slash and multiple words are necessary use a quote e.g "Hello world".
> ```
> ### channelDiscord: Optional[discord.channel.TextChannel] = None
> 
> 
>     1. Lookup by ID.
>     2. Lookup by mention.
>     3. Lookup by channel URL.
>     4. Lookup by name
> 
>     
## tube rolemention
 - Usage: `>tube rolemention <channelYouTube> <rolemention>`
 - Restricted to: `ADMIN`
 - Checks: `server_only`

Adds a role mention in front of the message

Extended Arg Info
> ### channelYouTube
> ```
> A single word, if not using slash and multiple words are necessary use a quote e.g "Hello world".
> ```
> ### rolemention: Optional[discord.role.Role]
> 
> 
>     1. Lookup by ID.
>     2. Lookup by mention.
>     3. Lookup by name
> 
>     


## Want to improve this cog?

Open a pull request with your changes to be reviewed.