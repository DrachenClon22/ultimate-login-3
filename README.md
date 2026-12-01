# Ultimate Login 3

[Русская версия](README_RU.md)

Lightweight authentication plugin for Paper/Purpur 26.3+ built with Java 25, SQLite, and GOST R cryptography. Designed for private SMPs and small-to-medium servers.

## Features

- **GOST Cryptography:**
  - Passwords are hashed using **PBKDF2-HMAC-Streebog-256** (GOST R 34.11-2012) with a per-user random salt.
  - Login IP history is encrypted with **Kuznyechik** (GOST R 34.12-2015) in CTR mode with CMAC integrity verification and a unique IV per record.
- **Session & Shared-VPN Protection:**
  - Auto-login sessions verify IP address, session TTL, and a **Client Fingerprint** (client brand, protocol version, locale, view distance, skin layers, main hand). Prevents session hijacking on shared VPN IPs when connecting from a different launcher or client setup.
- **Flexible Key Storage:**
  - The 256-bit Kuznyechik master key can be loaded via JVM flag (`-Dul.secret.key=...`), environment variable (`UL_SECRET_KEY`), an external file path, or a local `secret.key` file.

## Requirements

- Paper, Purpur, or compatible fork (`26.3+`)
- Java `25` or newer

## Installation

1. Download `UltimateLogin3.jar` from [Releases](../../releases) and drop it into `plugins/`.
2. Start the server to generate `config.yml`, `database.db`, and `secret.key`.
3. *(Optional)* Pass the master key via startup flags so it is not stored inside the server directory:
   ```bash
   java -Dul.secret.key="BASE64_256BIT_KEY" -jar purpur.jar
   ```

## Commands & Permissions

| Command | Description | Permission | Default |
| :--- | :--- | :--- | :--- |
| `/register <password> <confirm>` | Register an account | `ultimatelogin.register` | `true` |
| `/login <password>` | Log into an account | `ultimatelogin.login` | `true` |
| `/password change <old> <new>` | Change password | `ultimatelogin.password.change` | `true` |
| `/password logout` | Invalidate current session | `ultimatelogin.password.logout` | `true` |
| `/password user <player> set <new>` | Force-change a player's password | `ultimatelogin.admin.set` | `op` |
| `/password user <player> delete` | Delete an account | `ultimatelogin.admin.delete` | `op` |
| `/password user <player> history` | View decrypted IP login history | `ultimatelogin.admin.history` | `op` |
| `/password reload` | Reload config and locales | `ultimatelogin.admin.reload` | `op` |

## License

MIT
