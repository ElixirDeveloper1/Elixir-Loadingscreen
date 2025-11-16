# 🎨 Elixir Studios – FiveM Loading Screen  
**Compatible with ESX & QBCore | Drag & Drop Installation**

A modern, lightweight, and fully customizable loading screen for **FiveM** developed by **Elixir Studios**.  
Designed to work out-of-the-box with **ESX**, **QB-Core**, or any standalone setup.

Preview: https://files.catbox.moe/zl005g.webp

---

## 🚀 Features
- ✔️ Drag & Drop installation  
- ✔️ Works with ESX & QB-Core  
- ✔️ Customizable text, colors, music, logos & tips  
- ✔️ Clean & modern UI  
- ✔️ Optimized for performance  
- ✔️ Editable through `config.lua`  

---

## 📂 Installation
1. **Drag & Drop** the folder into your `resources` directory.  
2. Add the following line to your `server.cfg`:
 ensure elixir_loadingscreen

3. 3. Open `config.lua` and customize:
- Server name  
- Background image  
- Logo  
- Music  
- Loading tips  
- Colors & text  

---

## 🛠️ Configuration (config.lua)
All customization is done inside **config.lua**.  
Example:
```lua
Config = {}

Config.ServerName = "Elixir Studios RP"
Config.Logo = "images/logo.png"
Config.Background = "images/background.jpg"

Config.Music = {
 Enabled = true,
 File = "music/loading.ogg",
 Volume = 0.4
}

Config.Tips = {
 "Join our Discord for updates!",
 "Press F1 for keybinds.",
 "Respect other players for a better RP experience."
}
