The new JSON-based communications format will be fairly rudimentary, and is being used to provide compatibility with a new client being developed by Nurbs. This new format should hopefully remain fairly clear to developers. At present it may break compatibility with webClientAdmin.html in the main branch of the repo, but we anticipate that will be easily addressed by the time versioned releases begin.

1. A testing flag is to be added to the server config file, labelled "Use New Commo Protocol?:". Setting this to false will revert to the old behaviour.
2. All messages will now obey the following format:
```JSON
 {MSG_TYPE=$sometype, $MSG}
```
3. MSG_TYPE is a string variable denoting the message type. The current proposed messages types are:
    * CHAT   - an indicator that the message given is a chat message.
    * COMBAT - an indicator that the message given is a combat message (see special cases)
    * ROOM - an indicator that the message given is the descriptor of the current room.
    * STATUS - an indicator that the message given is the status table of the requesting user.
4. For combat, there is a special case, where $MSG should be followed by a dictionary giving the current HP, MP, and SAN of the user, as well as their MAX values. (currHP and maxHP, for example).
5. For STATUS, the message is not a string but a set of dictionaries of keyed values. The first dictionary is the same dictionary appended to a COMBAT message type. The second is a dictionary of character skills, keyed by skill name. The third is a dictionary of attribute duration keyed by the buff or debuff name. Only debuff and buff attributes will be included in the message (permanents, passives, and Special Abilities are not).
6. Additional message types can be defined as desire for certain client-side functionality necessitates. Open an issue to request it.
Finally:
7. With the exception of CHAT, ROOM, and COMBAT's main message, message types which are not supported for tidy printing or display by the client should be dropped. That is to say, while Chat, Combat, and Room messages must be displayed for pliability reasons, STATUS or other special message types, and the mini status update after the main COMBAT message, can and should be dropped.