## Overview


## Commands
<sub>**Permissions:** 🛠️ Bot Owner | 👑 Server Manager | 🛡️ Moderator | ♾️ Everyone</sub>

|       Command       |        Usage        |           Description           | Permission |
| ------------------- | ------------------- | ------------------------------- | ---------- |
| `history` | `[user]` | Shows a list of previous infractions. | ♾️ 🛡️ |
| `whois` | `<user>` | Shows information about an account. | 🛡️ |
| `kick` | `<user> <reason>` | Removes a user from the server. | 🛡️ |
| `warn` | `<user> <reason>` | Issues a warning. | 🛡️ |
| `mute` | `<user> <duration> <reason>` | Mutes a user. | 🛡️ |
| `unmute` | `<user> [note]` | Removes all active mutes. | 🛡️ |
| `ban` | `<user> <duration> <reason>` | Bans a user. | 🛡️ |
| `unban` | `<user> [note]` | Removes all active bans. | 🛡️ |
| `reason` | `<ID> <reason>` | Updates the reason of an infraction. | 🛡️ |
| `duration` | `<ID> <duration>` | Updates the duration of an infraction. | 🛡️ |
| `show` | `<ID>` | Shows information about an infraction. | 🛡️ |
| `purge` | `<quantity> [user]` | Purges a number of messages from the chat. | 🛡️ |
| `lock` | `[duration]` |  Locks a channel. | 🛡️ |
| `unlock` |  | Unlocks a channel. | 🛡️ |
| `addmod` | `<role>` | Adds a moderator role. | 👑 |
| `removemod` | `<role>`| Removes a moderator role.| 👑 |
| `listmods` | | Displays a list of moderator roles. | 🛡️ |
| `modlogs` | `[channel/disable]` | Sets or disables modlogs. | 👑 |
| `warndecay` | `<duration>` | Sets the decay duration for warnings. | 👑 |

## Settings

|       Setting       |       Default       |           Description           |
| ------------------- | ------------------- | ------------------------------- |
| modroles | None | Which roles should have moderator permissions? |
| modlogs | Disabled | The channel where mod logs will be displayed. |
| warndecay | 7d | How long do warnings take to fall off? |