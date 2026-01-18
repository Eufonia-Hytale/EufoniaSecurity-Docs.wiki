# Commands

All commands use relative coordinates. For example, `~0 ~0 ~0` means the block you're standing on, and `~5 ~0 ~3` means 5 blocks in front and 3 blocks to the side.

## /lock

**Usage:** `/lock <pin> <x> <y> <z>`

Locks a container with a PIN code. **Important:** Note that by allowing users to use this command, they might lock containers without crafting a Padlock first, so you might want to not give them the permission to use this command.

**Example:** `/lock 1234 ~0 ~-1 ~0` - Locks the container below you with PIN "1234"

**Permission:** `eufonia_security.lock.self`

---

## /unlock

**Usage:** `/unlock <pin> <x> <y> <z>`

Unlocks a container by entering its PIN. If users don't unlock their containers with this command, they will be prompted with an UI to enter the PIN, this command is only a fallback in case that it might be needed.

**Example:** `/unlock 5678 ~2 ~0 ~0` - Attempts to unlock a container 2 blocks away with PIN "5678"

**Permission:** `eufonia_security.unlock.self`

---

## /changelock

**Usage:** `/changelock <pin> <x> <y> <z>`

Changes the PIN on a container you own.

**Example:** `/changelock 9999 ~0 ~0 ~1` - Changes the PIN to "9999"

**Permission:** `eufonia_security.changelock.self`

**Note:** Only the container's owner can change its PIN (unless you're an admin).

---

## /removelock

**Usage:** `/removelock <x> <y> <z>`

Removes the lock from a container, making it accessible to everyone again.

**Example:** `/removelock ~3 ~0 ~0` - Removes the lock from a container 3 blocks away

**Permission:** `eufonia_security.removelock.self`

**Note:** Only the container's owner can remove its lock (unless you're an admin). The contents inside are kept safe.
