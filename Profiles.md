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