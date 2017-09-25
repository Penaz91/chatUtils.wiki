### The Default Configuration File

    capsDetection: true
    capsPercentage: 20
    capsReplacement: true
    minCapsSize: 5
    stringReplacement: true
    mentions: true
    notificationSound: "BLOCK_ANVIL_BREAK"
    chatCooldown: true
    cooldownMillis: 1000
    linesCleared: 120
    autoMessages: true
    autoMessagesDelay: 60
    messageList:
      - "This is a test broadcast!"
      - "This is another test broadcast!"
      - "&6Oh look! A 3rd test broadcast!, With color!"
    divider: "&9---------<>---------"
    broadcastLabel: "&6[&4Broadcast&6] "
    randomizedBroadcasts: true
    stringList:
      "!website": "http://your_website_here.com"

**capsDetection** enables or disables the caps detection, which helps avoiding people yelling in chat in all caps.

**capsPercentage** defines how many capital letters (in percentage) have to be written in chat to trigger the caps detection.

**capsReplacement** If enabled, the capital letters will be replaced with lowercase counterparts, as well as warning the player who triggered the detector. If Disabled, there will be just a warning.

**minCapsSize** Defines how many letters a message needs to have for the plugin to start counting capital letters.

**autoMessages** Enables the automatic broadcast feature, to send informative messages to your players.

**autoMessagesDelay** The time (in seconds) between messages

**messageList** The list of strings to choose between, when making a broadcast.

**divider** (Can be empty) A string to use as divider (both before and after the broadcast) to make your broadcast more visible

**broadcastLabel** The label your broadcasts should have before their text

**randomizedBroadcasts** Choose a random message from the list, instead of scrolling them one by one in succession

**stringReplacement** This is quite interesting, in fact it allows for strings to be replaced, according to the **stringList** map, so if you type "Visit our website at !website", people in chat will see "Visit our website at http://your_website_here.com"

**mentions** Allows to poke people in chat, by writing @<theirUsername>, so if you type @James in chat, James will receive a notification sound, defined in the **notificationSound** variable.

**chatcooldown** If enabled, Allows to avoid chat spam, by introducing a cooldown, in milliseconds, defined in **cooldownMillis**.