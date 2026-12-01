# Project Rules & Architecture (Ultimate Login 3)

## Tech Stack
- **Platform:** Paper `26.3+` (do NOT use legacy Spigot/Bukkit APIs).
- **Language:** Java `25` (use `record`, `var`, pattern matching, text blocks, and Virtual Threads).
- **Database:** SQLite via JDBC (`org.xerial:sqlite-jdbc`, provided by server) in WAL mode.
- **Cryptography:** Bouncy Castle Lightweight API (`org.bouncycastle.crypto.*`), NOT JCA `Cipher.getInstance()`.

## Strict Coding Guidelines
1. **Text & Chat:** NEVER use `org.bukkit.ChatColor` or `String` messages. Always use Kyori Adventure `Component` and `MiniMessage`. Use `player.locale()` (returns `java.util.Locale`).
2. **Commands:** Register all commands via Paper `LifecycleEvents.COMMANDS` using Mojang **Brigadier** in the bootstrapper. Do NOT use legacy `CommandExecutor` or `TabExecutor`.
3. **Concurrency:**
   - Run password hashing and DB operations off the main server thread.
   - Use a single-threaded executor backed by Virtual Threads (`Executors.newSingleThreadExecutor(Thread.ofVirtual().factory())`) for SQLite writes/reads to avoid `SQLITE_BUSY`.
   - Never mutate Bukkit/Paper world or player state asynchronously — switch back via `Bukkit.getGlobalRegionScheduler()` or `player.getScheduler()`.
4. **Cryptography (GOST R):**
   - **Passwords:** PBKDF2-HMAC-Streebog-256 (`GOST3411_2012_256Digest`) with a random 16-byte salt per user. Compare hashes in constant time (`MessageDigest.isEqual`).
   - **IP History:** Kuznyechik (`GOST3412_2015Engine`) in CTR mode (`SICBlockCipher`) + CMAC (`CMac`) with a random 16-byte IV per record.
   - **Client Fingerprint:** HMAC-Streebog-256 using the server master key.
5. **Security:** Cancel all player interactions (movement, chat via `AsyncChatEvent`, commands except `/login` and `/register`, inventory clicks, item drops/pickups, hand swaps, damage, block break/place, potion effects etc.) until authenticated.
