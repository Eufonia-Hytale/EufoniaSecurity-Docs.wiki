# Configuration

EufoniaSecurity can be configured via the `config.json` file in the plugin's data directory.

### Config File Location

```
mods/Eufonia_EufoniaSecurity/config.json
```

### Available Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `PinLength` | Integer | `4` | The required length for PIN codes (e.g., 4 means PINs must be exactly 4 digits) |
| `OwnerRequiresPin` | Boolean | `false` | When enabled, forces container owners to enter the PIN (disables auto-unlock for owners) |
| `AuthorizedRequiresPin` | Boolean | `false` | When enabled, forces authorized players to enter the PIN (disables auto-unlock for authorized players) |
| `OperatorBypassEnabled` | Boolean | `true` | When enabled, server operators and admins can bypass locked containers without the PIN. Set to `false` to require everyone (including OPs) to enter the correct PIN |
| `PinCacheDurationSeconds` | Integer | `300` | How long (in seconds) a container stays unlocked after entering the correct PIN. Set to `0` to require the PIN every time |
| `ShowPrefillUiOnCachedAccess` | Boolean | `false` | When enabled, shows the PIN entry UI with the cached PIN prefilled instead of auto-unlocking. The player can press Enter to confirm access |
| `MaxFailedAttempts` | Integer | `3` | Maximum number of failed PIN attempts before a player is locked out from a container |
| `LockoutDurationSeconds` | Integer | `300` | How long (in seconds) a player is locked out after exceeding the maximum failed attempts |
| `ProtectSupportBlockEnabled` | Boolean | `true` | When enabled, prevents breaking blocks directly below locked containers. When disabled, players can break support blocks under locked containers |
| `ShowBypassMessages` | Boolean | `true` | When enabled, players see chat messages when they bypass locks as owner, authorized player, operator, or admin. Set to `false` to disable these messages |

### Example Config

```json
{
  "PinLength": 4,
  "OwnerRequiresPin": false,
  "AuthorizedRequiresPin": false,
  "OperatorBypassEnabled": true,
  "PinCacheDurationSeconds": 300,
  "ShowPrefillUiOnCachedAccess": false,
  "MaxFailedAttempts": 3,
  "LockoutDurationSeconds": 300,
  "ProtectSupportBlockEnabled": true,
  "ShowBypassMessages": true
}
```

**Note:** After changing the config, restart your server for the changes to take effect.

## For Server Owners

### Setting Up Permissions

Grant the basic permissions to all players so they can protect their belongings:

- `eufonia_security.unlock.self`
- `eufonia_security.changelock.self`
- `eufonia_security.removelock.self`

The permission to lock with a command, is only needed if you want to give users the ability to lock containers without using the Padlock item. By giving them this permission, be aware that the Padlock item will no longer be required to lock containers (Making it easier to lock containers but that is your choice to make).
- `eufonia_security.lock.self`

Grant admin permissions only to trusted staff members who need to help players with locked container issues.
