# LyrHifi

**Your Lyrion Music Server or Roon library, played bit-perfect on computers,
streamers and Android phones, with a correction profile for every room and
every pair of headphones.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/lyrdsp-response-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="images/lyrdsp-response-light.png">
  <img alt="The LyrDSP web interface showing the overall response of a living room correction profile" src="images/lyrdsp-response-light.png">
</picture>

## What you can do

- **Play your library bit-perfect.** Music from Lyrion Music Server (LMS) or
  Roon reaches your DAC sample for sample, on a computer, a streamer or an
  Android phone, PCM and DSD alike.
- **Use a USB DAC with an Android phone.** LyrDroid drives the DAC with its own
  USB driver, at the rate of each track, PCM and DSD, and shows whether the
  playback is bit-perfect.
- **Correct each room and each pair of headphones.** Every player gets its own
  profile: parametric EQ for room modes, FIR filters from your measurements,
  gain, delay and crossfeed for headphones.
- **Choose the conversion for each DAC.** Upsample to high PCM rates or to DSD,
  or keep the original rate, player by player.
- **See what you hear.** The response graph shows the effect of every filter
  and of the whole profile before you save it.
- **Manage everything from a browser.** The web interface works on desktop and
  on phone; your music server keeps driving playback as usual.

## Products

### LyrPlayer

The player for your computer or streamer. It runs on macOS, Linux, FreeBSD and
Windows, plays from LMS or Roon directly or through LyrDSP, and sends the
music to your DAC untouched. With LMS it takes the place of Squeezelite, and
on Windows it plays through ASIO natively. A USB DAC that is switched off or
unplugged picks up again where it left off.

[Install and documentation](https://github.com/LyrHifi/lyrplayer#readme)

### LyrDSP

The sound processor between your music server and your players. It gives each
player its own correction profile and conversion, changes them even in the
middle of a track, and installs as an LMS plugin or runs in Docker.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/lyrdsp-players-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="images/lyrdsp-players-light.png">
  <img alt="LyrDSP players page with three players, each with its own DSP profile" src="images/lyrdsp-players-light.png">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/lyrdsp-profile-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="images/lyrdsp-profile-light.png">
  <img alt="LyrDSP profile editor with equalizer bands, crossfeed and the response of the selected band" src="images/lyrdsp-profile-light.png">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/lyrdsp-mobile-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="images/lyrdsp-mobile-light.png">
  <img alt="LyrDSP players page on a phone" src="images/lyrdsp-mobile-light.png" width="300">
</picture>

[Install and documentation](https://github.com/LyrHifi/lyrdsp#readme)

### LyrDroid

Your Android phone as a hi-fi player. It plays from LMS, Roon or LyrDSP on a
USB DAC through its own USB driver, bit-perfect in PCM and DSD, without the
Android audio stack. It also plays in hi-res on the built-in DAC of
LG V series phones and of digital audio players such as HiBy, Cayin and FiiO,
and on the other outputs of the phone. It starts
when you plug in the DAC, pauses for a call and resumes after it.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/lyrdroid-status-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="images/lyrdroid-status-light.png">
    <img alt="LyrDroid status page" src="images/lyrdroid-status-light.png" width="250">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/lyrdroid-drawer-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="images/lyrdroid-drawer-light.png">
    <img alt="LyrDroid menu" src="images/lyrdroid-drawer-light.png" width="250">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/lyrdroid-settings-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="images/lyrdroid-settings-light.png">
    <img alt="LyrDroid settings" src="images/lyrdroid-settings-light.png" width="250">
  </picture>
</p>

[Install and documentation](https://github.com/LyrHifi/lyrdroid#readme)

### For developers

[slimproto-rs](https://github.com/LyrHifi/slimproto-rs) is the Rust library
LyrPlayer and LyrDSP use to talk to LMS, available for your own players.

## Use cases

### A computer or streamer next to your DAC

Bit-perfect playback in the living room or at the desk.

<img alt="Your music server, LyrPlayer and the DAC" src="images/use-case-player.svg">

### Room correction for the speakers, crossfeed for the headphones

One LyrDSP serves the whole house, with a different profile for each player.

<img alt="Your music server, LyrDSP and two LyrPlayers, one with speakers and one with headphones" src="images/use-case-house.svg">

### A phone and a USB DAC

Your library on the go, straight to the DAC.

<img alt="Your music server, LyrDroid on the phone, a USB DAC and headphones" src="images/use-case-phone.svg">

### Your headphone profile on the phone too

The same correction you use at home, on the phone.

<img alt="Your music server, LyrDSP, LyrDroid on the phone, a USB DAC and headphones" src="images/use-case-phone-dsp.svg">

Roon works as the music server in every case. A few conveniences that rely on
the LMS web interface, such as the Music page of LyrDroid, need LMS.

## Get started

- **LyrPlayer**: [install it](https://github.com/LyrHifi/lyrplayer#releases) on each computer or streamer with a DAC.
- **LyrDSP**: [install it](https://github.com/LyrHifi/lyrdsp#installation) as an LMS plugin or with Docker.
- **LyrDroid**: [install it](https://github.com/LyrHifi/lyrdroid#installing) on your Android phone.

## License

The LyrHifi repositories are free software, released under the GNU General
Public License, version 3 or any later version.
