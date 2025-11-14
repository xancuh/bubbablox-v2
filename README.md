<div align="center">
  <img src="https://zawg.ca/assets/ecsr/bblogo.png" alt="BUBBABLOX" width="400" />
  
  **Any issues or enquiries should go to @harryzawg on Discord. I do not own this source.**
</div>

---

*Original guide by [SrCookie450](https://github.com/SrCookie450). Updated and fixed by [harryzawg](https://github.com/harryzawg).*

---

# 📦 Dependencies

- [Node.js](https://nodejs.org/dist/v18.16.1/node-v18.16.1-x64.msi) — *Renderer/Build panel*
- [PostgreSQL](https://sbp.enterprisedb.com/getfile.jsp?fileid=1258627) — *Database*
- [.NET 6.0](https://builds.dotnet.microsoft.com/dotnet/Sdk/6.0.412/dotnet-sdk-6.0.412-win-x64.exe) — *Website backend*
- [Go](https://go.dev/dl/go1.20.6.windows-amd64.msi) — *Asset validation*
- [Python 3.12](https://www.python.org/ftp/python/3.12.8/python-3.12.8-amd64.exe) — *Image validation* (make sure to add to PATH.)
- Python packages: `fastapi`, `aiohttp`, `pydub`, `uvicorn`, `python-magic`, `python-magic-bin==0.4.14`, `python-multipart`, `cryptography` (requires **FFMPEG**)

---

# 🖥️ System Requirements

- Windows 10 or higher (Linux untested — use Wine or run Windows VM via Proxmox/VPS)
- A **10-character domain** with HTTP + HTTPS support
- Basic experience with servers, websites, and development

---

# 🗄️ Database Setup

1. Open **Command Prompt** and navigate to your PostgreSQL `bin` directory:
   ```
   C:\Program Files\PostgreSQL\<version>\bin
   ```
2. Copy `schema.sql` from `api/sql` into that folder.
3. Run:
   ```
   psql --username=** --dbname=* < schema.sql
   ```
   - `*` = database name (use `postgres` if unsure)
   - `**` = PostgreSQL username (default: `postgres`)

---

# ⚙️ Backend Configuration

### 1. Rename Config Files
- Rename `appsettings.example.json` → `appsettings.json` inside `Roblox/Roblox.Website`.
- Update the Postgres line:

```json
"Postgres": "Host=127.0.0.1; Database=*; Password=yourpassword; Username=**; Maximum Pool Size=20"
```

### 2. Fix Directory Paths
Press **CTRL + H** and replace:
```
C:\\Users\\Admin\\Desktop\\Revival\\ecsr\\ecsrev-main\\services\\
```
with your own BubbaBlox folder path, e.g.
```
C:\\MyFolder\\BubbaBlox\\
```

### 3. Rename & Update Other Files
- Rename `game-servers.example.json` → `game-servers.json`
- In `renderer/`, rename `config.example.json` → `config.json`
- Sync authorization keys between `renderer/config.json` and `appsettings.json`

---

# 🖼️ Thumbnails + Frontend Setup

1. In `Roblox.Website/Middleware/CorsMiddleware.cs`, replace all `bbblox.org` with your domain.
2. Inside `api/`, create:
   ```
   storage/asset
   public/images/thumbnails
   public/images/groups
   ```
3. Build admin panel:
   ```bash
   npm i
   npm run build
   ```
4. In `2016-roblox-main`, rename `config.example.json` → `config.json` and set your domain.
5. Run build steps for both `2016-roblox-main` and `renderer`.

---

# 🤖 Discord OAuth Setup

1. Create an app at the [Discord Developer Portal](https://discord.com/developers/applications).
2. Replace OAuth2 client ID + secret in `appsettings.json`.
3. Add redirect URLs:
   ```
   https://your.domain/discordcb
   https://your.domain/forgotcb
   https://your.domain/logincb
   ```
4. Copy these URLs back into `appsettings.json`.

---

# 🛠️ RCC Domain Patch

> **Your domain MUST be exactly 10 characters** or RCC will not work correctly.

1. Download **HxD**.
2. Open `RCCService.exe` in HxD.
3. Replace `bbblox.org` with your own 10-character domain.
4. Do the same for the client.
5. Update domain in `AppSettings.xml`.

> If using a custom client/RCC, update hashes in `ClientData.cs` and fix NS1/NS2/NS3 values.

---

# 🔑 RCC Access & Settings Keys

1. Open **Registry Editor**:
   ```
   HKEY_LOCAL_MACHINE → SOFTWARE → WOW6432Node → ROBLOX Corporation → Roblox
   ```
2. Create string values:
   - `AccessKey` = your `RccAuthorization` value
   - `SettingsKey` = any name you choose
3. Update `AllowedQuietGetJson` in `appsettings.json` with:
   ```
   RCCServiceYourSettingsKey
   YourSettingsKey
   ```
4. Rename JSON in `Roblox.Libraries/Json` to:
   ```
   RCCServiceYourSettingsKey.json
   ```

---

# 🔐 RCC Public Keys

Run `Generate.py` in `Roblox.Website/RSA` to create public/private keys.

## 2016 & 2018
- Search for `BGIAA` in HxD
- Replace key up to last `=` with contents of `PublicKey2016.pub`

## 2020
- Search for `MIIBI`
- Replace each public key with `PublicKey2020.pub`
- Replace **every** key occurrence

## Client
Same process as RCC (except 2020 clients only have 1 key).

---

# 🚀 Final Setup

1. Run:
   ```
   runall.bat
   ```
2. Visit:
   ```
   https://your.domain
   ```
3. Create accounts:
   - Create **ROBLOX** or any admin account
   - In `/admin`, create user ID **2500** named `UGC`, then “Nullify Password”
   - Create user ID **12** named `BadDecisions`

> If signup takes 15–20 seconds then errors, try logging in anyway — this is due to broken avatar rendering.

---

# 🎮 Joining a Game (Client)

1. Get join script:
   ```
   /game/get-join-script?placeid=<placeid>
   ```
2. In Command Prompt, run:
   ```
   CLIENTNAME.exe <output of join script>
   ```
Your client should work now!
---

# ❓ FAQ / Common Errors

## RCC (2018/2020) crashes when joining/rendering R15
Install DirectX or ensure 3D acceleration is enabled.

## Renderer StartProcessException after ThumbnailGenerator::click
Missing 3D acceleration. Try [**Mesa 32-bit**](https://github.com/lightningterror/Mesa3D-Windows/releases/tag/mesa-21.0.3).

## Joining game shows ID = 17
Possible issues:
- Ports not forwarded
- Wrong GSIPAddress
- RCC not loading properly

## CURL spam, dmp/ini files, or 400 Bad Request
Delete everything in:
```
%localappdata%\Roblox\logs
```
##
