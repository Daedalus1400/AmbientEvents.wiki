# Description:
The chat action sends a message to the player's chat.

Added in release version 0.2.0

# Arguments:
## type
Must be "chat".

## message
Accepts a string. 

## chance
Accepts a positive integer.  Default value is 1.

# Example Usage:
The following example sends "Hello World!" to the player's chat:

    {"type": "chat", "message": "Hello World!"}