# Permissions

## Player Permissions

These permissions are for regular players:

| Permission | Description |
|------------|-------------|
| `eufonia_security.lock.self` | Allows locking containers with a command |
| `eufonia_security.unlock.self` | Allows unlocking containers with a command |
| `eufonia_security.changelock.self` | Allows changing PINs on owned containers with a command |
| `eufonia_security.removelock.self` | Allows removing locks from owned containers with a command |

## Admin Permissions

Server administrators can use these permissions to manage locked containers:

| Permission | What It Does |
|------------|--------------|
| `eufonia_security.admin` | Full admin access. Bypasses all security checks |
| `eufonia_security.lock.admin` | Can lock any container |
| `eufonia_security.unlock.admin` | Can open any locked container without the PIN |
| `eufonia_security.changelock.admin` | Can change the PIN on any container |
| `eufonia_security.removelock.admin` | Can remove locks from any container |

**Server Operators** (players in the OP group) automatically have full admin access to all locked containers (unless `OperatorBypassEnabled` is set to `false` in the config).

## What Admins Can Bypass

With admin permissions (when `OperatorBypassEnabled` is `true`), you can:

- Open any locked container without knowing the PIN
- Change the PIN on containers you don't own
- Remove locks from containers you don't own
- Skip the lockout timer after failed attempts

When an admin bypasses a lock, they'll see a message confirming they accessed it with admin privileges.

**Note:** Server owners can disable operator bypass by setting `OperatorBypassEnabled` to `false` in the config. When disabled, operators and admins must enter the correct PIN like any other player.
