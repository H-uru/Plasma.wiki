A concept for the input of characters using the D'ni font.

## Interface

To switch to D'ni font input, while in text input mode (the cursor is visible in the chatbox), the user presses a key combination (e.g. Ctrl+D). From this point on, typing characters inputs the D'ni equivalent (according to some [existing font mapping](https://archive.guildofarchivists.org/wiki/D%27ni_(language)#Mappings)). To switch back to 'normal' input, the user presses the key combination again. A message can thus consist of parts normal font and parts D'ni font.

The Ctrl+D combination only works in text-input mode to prevent accidental input mode changing while doing other things.

If the user does not press Ctrl+D before pressing Enter to send the message, the D'ni text mode is retained, so the next message input will be D'ni too, until the user presses Ctrl+D again.

Possibly there is some visual indication of the active mode (normal or D'ni), such as an indication on the mini KI, something near the chatbox input, or an aspect of the text cursor (color, shape, etc).

## Implementation

One part of the implementation is the question of how to represent the normal vs D'ni font information in data. One solution could be for messages to contain new, special, invisible characters which indicate switching the mode: "switch to D'ni" and "switch to normal". Such a character would dictate the text following it to be rendered using either D'ni or normal font.

Alternatively just a single special character could be used: "switch mode". However, two special characters are probably more future-proof, less error-prone, and allow each message to start with either of the two characters based on the currently active mode (see below).

For example, if a user executes the following actions: (starting in normal mode)

- Type "The D'ni word for peace is "
- Press Ctrl+D
- Type "sora"
- Press Ctrl+D
- Press Enter

The message data would look something like this: `<NormalStart>The D'ni word for peace is <DniStart>sora<NormalStart>` with the two kinds of invisible special characters indicated between brackets. After these actions, the input mode is reset to normal (note that, had the second Ctrl+D not been pressed, then the input mode would remain as D'ni after sending the message). The message is displayed as expected: the four characters of the word 'sora' are displayed in the D'ni font.

If possible, the two special characters would be chosen in such a way that they render as invisible even on older clients, so that users on those clients would simply see: "The D'ni word for peace is sora", all in normal font.