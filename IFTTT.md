## Setting up IFTTT With Phlex (UPDATED)

1. Head on over to <https://ifttt.com/> and create an account.
2. Go to the "applets" page.
3. Click "New applet".
4. Click the blue + button for IF THIS.
5. Search for "Assistant".
6. "Say a phrase with a Text Ingredient".
7. What do you want to say:
      * Language parsing has been updated to use API.ai for all commands, so no need for separate URL's for separate commands.
      * Depends on the command you want to use.  I use "Tell Plex to", "I want to watch", and I want to download" for playback, control, and fetch commands respectively.
      * You can mostly use whatever you want, but some triggers are reserved - these should work.
      * Put the $ sign where the thing you're sending to Phlex goes.
      * > "Tell plex to $"

8. Save it.

9. Click the "then that" button.

10. Search for "Webhooks".

11. Pick "Make a web request", the only option.

12. Open the Phlex web UI, click the button under "Click to copy IFTTT URL:".  The URL should be copied to your clipboard, and look something like this:

       http://{YOUR_SERVER_ADDRESS}/Phlex/api.php?**say**&apiToken=asdfaksdfjasae670a877d1a1e5931f5cbf326c&command={{TextField}}

12a. The "say" paramater tells Phlex to parse the command with API.ai, giving your greater flexibility over your commands.  If you wish to use the "legacy" paramaters, you can replace 'say' with either 'play','control', or 'fetch' to create specific commands for those triggers.

13. Click "Create Action", test it out.

13b. Repeat for a download and "control playback" command if you chose to use legacy commands.