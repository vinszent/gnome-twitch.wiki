Install Flatpak >= 0.6.13: http://flatpak.org/getting.html

```sh
# Add gnome repo if you have not already:
flatpak --user remote-add gnome https://sdk.gnome.org/gnome.flatpakrepo

flatpak --user remote-add tingping https://dl.tingping.se/flatpak/tingping.flatpakrepo
flatpak --user install tingping com.vinszent.GnomeTwitch
```

If this is your first installed flatpak you will need to restart your session for it to show up in your normal launcher. Alternatively you can run `flatpak run com.vinszent.GnomeTwitch`.

To update it in the future `gnome-software` will do this automatically or you can run `flatpak --user update` occasionally.
