# NXpotify

An unofficial [Spotify Connect](https://www.spotify.com/connect/) client for the Nintendo Switch.
Based on https://github.com/Happynico7504/spotify-wiiu

> **Requires a Spotify Premium account.**
> Not affiliated with or endorsed by Spotify AB.

Tap the cover art to pause, swipe right to skip, left to rewind, tap on timeline to skip to the segment. 

Enjoy!

![NXpotify now-playing screen](screenshot-1.jpg)
<img width="1280" height="720" alt="2026061714194100-9B58DE145B4A9B8A7451479606CF81B9" src="https://github.com/user-attachments/assets/218ce754-593a-475f-90bd-94ed6028729f" />

[Discord](https://discord.gg/dv28MgtaNn)

If zeroconf discovery does not work on your network, you can generate credentials manually with librespot:

```sh
librespot --name "nxpotify-setup" --cache /tmp/ls-cache
# open Spotify, select "nxpotify-setup", then Ctrl+C
python3 tools/make_creds.py /tmp/ls-cache/credentials.json
# copy the output spotify_saved_creds.bin to SD:/
```

## Building from source

### Prerequisites

- [devkitPro](https://devkitpro.org/wiki/Getting_Started) with the Switch dev package:

  ```sh
  dkp-pacman -S switch-dev
  ```

- **Tremor (integer Vorbis decoder)** -- install from portlibs or let the Makefile fall back to the vendored copy:

  ```sh
  dkp-pacman -S switch-libvorbisidec   # optional; Makefile detects it automatically
  ```

- **mbedTLS, libcurl, SDL2, SDL2_ttf** (all included in `switch-dev` or installable via dkp-pacman)

### Build

```sh
make         
```

Deploy to a Switch running a nxlink server:

```sh
nxlink -a <switch-ip> -s nxpotify.nro
```

Ported from [spotify-wiiu](https://github.com/Happynico7504/spotify-wiiu) by Nico Christmann.

## License

[MIT](LICENSE)

## Support

If you'd like to support development:

- USDT (TRC20): `TCJ4HMJF3JHQG66khYTj98Em7v74j3cry9`
- Bitcoin: `bc1qaeypp2m5h74alrmhyu4zvzf3yyf58k6mcw7868`
- Monero: `45npN9u6zMFE7xMxfszfWBX2jdDdtZaogcGex4s5D7QDNsGPtbXjtjtXpbx9cnxLaKXC1KzGgckN2fMwrYrw5yqPTG2KiPj`
