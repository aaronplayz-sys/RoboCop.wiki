# Tube a cog originally made by [CBD-cogs](https://gitlab.com/CrunchBangDev/cbd-cogs)

Posts in a channel every time a new video is added to a YouTube channel. This cog is a YouTube Notifier for discord has been modified by me to make it work with red on newer versions.

## Why was the cog modified?

In the Tube folder in `__init__.py` the line to add/load the cog was not awaited causing the cog to not be loaded. In older versions red discord bot this would work fine. In newer versions of red discord bot the bot uses newer versions of python, requiring `await` to be needed.

## Want to improve this cog?

Open a pull request with your changes to be reviewed.