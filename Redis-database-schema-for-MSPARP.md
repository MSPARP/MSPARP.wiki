This is all from memory so apologies if it isn't 100% accurate. Also there are some differences between what was on the server (commit 2c8377b149aef768503009396d0065317bfc35e6) and the latest master branch (with the redesign/archiving changes), and what's written here is based on the former, both because the latter was pretty much abandoned and because the former is more firmly embedded in my memory.

## 1. Sessions

A person's global session data is stored in two keys - `session.<session_id>` and `session.<session_id>.meta`.

`session.<session_id>` is a hash with the following fields:

* `character` - the id of a character. This should match one of the keys in the `CHARACTER_DETAILS` dict in lib/characters.py.
* `acronym`
* `name`
* `color`
* `quirk_prefix`
* `case`
* `replacements` - this is encoded as a JSON string when stored in Redis because Redis doesn't allow nesting. There's some magic in lib/sessions.py to unpack it so it becomes an array when sent to the client.
* `quirk_suffix` - added in the quirks2/archive2 branches, not currently on the server.
* `regexes` - see `replacements`, added in the quirks2/archive2 branches, not currently on the server.

The `character` field is mandatory, but all the others are optional. If they're missing, they are filled in with the corresponding character's data from lib/character.py. This saves memory by allowing the server to not store someone's data if they're just using their character's default settings, but it's something I kinda regret because it makes the code 4 times more complicated.

`session.<session_id>.meta` is a hash with the following fields:

* `group` - set to `user`, not currently used by anything. Because the keys are copied from global session data to chat-specific session data when a person first enters a chat, setting this to `globalmod` was previously used to give people global mod powers. This was removed because of a bug that allowed a person's global group field to be set to `mod` when they were modded as well as their chat-specific group. I still haven't figured out what originally caused that bug though.
* `last_ip` - the person's IP address. Only updated when the person joins a chat.

A person's picky keys control which characters they are matched up with. `session.<session_id>.picky` is a set which stores the ids of the characters they're looking for. `session.<session_id>.picky-options` is a hash which stores their NSFW and script/paragraph settings. It can contain two fields:
* `nsfw` - a value of `0` means SFW only, `1` means NSFW only, and not set means no preference.
* `para` - a value of `0` means script only, `1` means paragraph only, and not set means no preference.

`session.<session_id>.chats` is a set containing the urls of all of a person's chats. The only time it's used is by the global mod script to work out which chats to set the person's group in.

## 2. Session chats

A person's chat-specific session data is also stored in two keys - `session.<session_id>.chat.<chat_url>` and `session.<session_id>.meta.<chat_url>` - serving pretty much the same purpose as the global session keys.

`session.<session_id>.chat.<chat_url>` is a hash with the same structure as `session.<session_id>`. When a person first visits a chat, the session-specific key is copied from the global key, so they enter with whatever character details they have set on the homepage.

`session.<session_id>.meta.<chat_url>` is a hash with two fields:

* `group` - one of `globalmod`, `mod`, `mod2`, `mod3`, `user`, `silent`. `globalmod` is a God Tier mod, `mod` is a Professional Wet Blanket, `mod2` is a Bum's Rusher and `mod3` is an Amateur Gavel-slinger.
* `counter` - this is a number which is used to uniquely identify a user in a chat. Obviously broadcasting session ids is dangerous because it makes it really easy to impersonate other people, so instead each person is assigned a number which the front end can then use to identify which person an action refers to. My first thought was to encrypt the session id and have the front end use the ciphertext, but I decided not to because that would allow people to be tracked across different chats. In hindsight it occurs to me that I could have encrypted the chat URL along with the session id.

## 3. Chats

A chat's metadata is stored in the `chat.<chat_url>.meta` key. It's a hash with the following fields:

* `type` - one of `unsaved`, `saved`, or `group`. One-on-one chats are created as `unsaved`, then become `saved` when someone clicks the save button. Moderator actions, topics and autosilencing only work in group chats.
* `counter` - the current maximum counter value for the chat. This is incremented whenever someone new enters the chat, so each person ends up with a unique counter.
* `topic` - only set in group chats.
* `autosilence` - only set in group chats. If set to 1, autosilence is on, not set means autosilence is off.

Chats also have the following keys:

* `chat.<chat_url>` - a list containing the messages in the chat.
* `chat.<chat_url>.online` - a set of session ids, indicating the people who are online.
* `chat.<chat_url>.idle` - a set of session ids, indicating the people who are idle.
* `chat.<chat_url>.counters` - a hash with counters as keys and session ids as values. Used to look up a person by their counter when receiving an action.
* `chat.<chat_url>.characters` - a set containing the character ids of all the characters who have appeared in the chat. Used by one-on-one chats to generate the tags when using the post to Tumblr button. This is somewhat limited by the fact that the tags have to match the character id - for example chats containing John are tagged as "john" where "john egbert" would be preferable.

## 4. Archiving

* `archive-queue` - a zset storing chat urls, with a timestamp as the score, indicating which chats are queued for archiving to MySQL. A chat is added to the archive queue when a person enters a chat. Each time the chat is archived the reaper checks whether anyone is still online, and if they are, it re-adds it to the queue. Only `saved` and `group` chats are added to the archive queue.
* `delete-queue` - same as above, but indicating which chats are queued for deletion from Redis. Chats are removed from the delete queue when someone enters a chat, and added to it when the last person leaves. All chats are added to the delete queue, so a chat that remains `unsaved` will be deleted without ever being sent to the archive. The idea behind this is to save memory by only keeping chats people care about enough to save. It doesn't work very well though because telling people that they needed to click save turned out to be a bit of a fruitless exercise.
* `all-sessions` - a zset storing everyone's session ids. This is used to delete people's global session data after a certain period of inactivity.
* `chat-sessions` - a zset storing every session id-chat-id pair. Same as `all-sessions` but for chat-specific session data.

## 5. Online-ness

* `searchers` - a zset storing session ids of everyone who is searching. Searching involves the front end sending repeated requests to the server to keep its session id in the list, and the matchmaker checks the people in the set every second in order to match them up. It would be more efficient to only check for matches when a new person starts searching, but overall the matchmaker was the part of the code that had the least problems so it was never a priority.
* `chats-alive` - a zset storing chat id-session id pairs for everyone who is online. The score is updated every time a person sends a request to the chat server. This is used to send timeout messages for anyone who goes offline without sending a quit message.
* `longpoll-timeout` - a zset storing the urls of all the chats which are active right now. In order to prevent socket timeouts on the long polling requests a blank message is sent to the chats in this list every 3 minutes, forcing the front end to send a new request.
