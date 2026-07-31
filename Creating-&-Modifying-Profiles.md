Dotulous works off of "dotfile profiles" that can be hot-swapped into the system. These are stored in `$HOME/.dotulous`. 

If this directory doesn't yet exist, run `dotulous` and it will generate it. *Don't make it manually*, as there's a "meta" file that also needs to be placed in there.

The directory structure looks something like this;
```
- 📂.dotulous/
        - 📄 meta.json
        - 📂 ProfileOne
                - 📄 config-file.json
                - 📄 another-config-file.json
                - 📄 manifest.json
        - 📂 ProfileTwo
                - 📄 config-file.json
                - 📄 another-config-file.json
                - 📄 manifest.json
```

- The `meta.json` file should **never** be modified manually, only ever by Dotulous itself. It is how Dotulous tracks what profile is currently loaded to the system, and what profiles are trusted.
- Profiles are stored per-folder, with the `manifest.json` being the defininig file that Dotulous uses to load your profile. Your profile-specific configurations go here.

## Creating/Modifying Profiles
To create a new profile, run `dotulous create {name}` with your chosen name in-place of `{name}`. This will create a new profile directory as well as it's `manifest.json`.
If your modifying an already-existing profile you can just modify it directly in the directory, no need to re-run `create`.

As explained prior, the `manifest.json` file is what Dotulous uses to load your profile. In that file, you'll need to define the following.
- The name of the profile.
- `manifest_path` and `repo_path` can be ignored, these are set by Dotulous internally.
- The `files` array is the most important, this is what files should be sent where inside your system when the profile gets loaded. The key is the config file *relative to the profile folder*, and the value is where the file will get symlinked to *relative to the user's `$HOME` folder.* These symlinked files are then removed once the profile is unloaded.
- The `pre_commands`, `post_commands` and `removal_commands` are system commands ran inside of a new `sh` shell for restarting applications or reloading environments.
    - `pre_commands` run before the profile is loaded.
    - `post_commands` run after the profile is loaded.
    - `removal_commands` run to remove/unload the profile.


Here's an example profile setup from my personal configuration;

![A `ls` readout of a directory containing several configuration files for Hyprland, Waybar, Wofi, zsh and others.](https://github.com/user-attachments/assets/3c7861df-928b-472f-a04c-edb533780aa2)

With my manifest;
```json
{
  "name": "Fyre",
  "manifest_path": "/home/sam/.dotulous/Fyre/manifest.json",
  "repo_path": "/home/sam/.dotulous/Fyre",
  
  "files": {
    "dunstrc": ".config/dunst/dunstrc",
    "kitty.conf": ".config/kitty/kitty.conf",
    "zshrc": ".zshrc-override",

    "hyprland/hyprland.conf": ".config/hypr/dotfile-override.conf",
    "hyprland/hyprlock.conf": ".config/hypr/hyprlock.conf",
    "hyprland/hyprpaper.conf": ".config/hypr/hyprpaper.conf",
    "wallpaper.png": ".config/hypr/wallpaper.png",

    "waybar/config": ".config/waybar/config",
    "waybar/style.css": ".config/waybar/style.css",

    "wofi/config": ".config/wofi/config",
    "wofi/style.css": ".config/wofi/style.css"
  },

  "pre_commands": [
    "rm ~/.config/hypr/dotfile-override.conf",
    "rm ~/.zshrc-override"
  ],
  "post_commands": [
    "killall hyprpaper",
    "hyprctl reload",

    "killall waybar",
    "nohup waybar >/dev/null 2>&1 &",
    "nohup hyprpaper >/dev/null 2>&1 &"
  ],
  "removal_commands": [
    "killall hyprpaper",
    "touch ~/.config/hypr/dotfile-override.conf",

    "hyprctl reload",

    "killall waybar",
    "nohup waybar >/dev/null 2>&1 &",
    "nohup hyprpaper >/dev/null 2>&1 &"
  ]
}
```