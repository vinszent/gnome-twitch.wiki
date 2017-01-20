Install Flatpak >= 0.6.13: http://flatpak.org/getting.html

```sh
flatpak install --from https://dl.tingping.se/flatpak/gnome-twitch.flatpakref
```

If this is your first installed flatpak you will need to restart your session for it to show up in your normal launcher. Alternatively you can run `flatpak run com.vinszent.GnomeTwitch`.

To update it in the future `gnome-software` will do this automatically or you can run `flatpak --user update` occasionally.
