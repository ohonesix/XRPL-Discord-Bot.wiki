So you've got the bot running, but a new version is out and you want the latest features? Thankfully upgrading is pretty easy.

1. Backup your existing `src/settings.ts` file by copying it and pasting it somewhere else.
2. Download the [latest release](https://github.com/jacobpretorius/XRPL-Discord-Bot/releases) from GitHub.
3. Extract the contents.
4. Copy the new files to wherever you installed the bot originally, replace everything.
5. Make the same changes to the `src/settings.ts` you had before, do this manually so you can see if any setting formats changed or new settings are added you need to turn on/off and configure for the new features to start working.
6. Build and run the bot as you did before. Either directly, or by building a new Docker image.

That's all!