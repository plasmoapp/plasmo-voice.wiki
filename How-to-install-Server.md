Before installing the plugin, make sure your voice chat port is open. It's `60606 UDP` by default, but you can change it in config if you want to. If you are using Minecraft-specific hosting, try setting it to the same port used by the Minecraft server. The Standart port should work fine on VPS or Dedicated servers.

Also, be aware that you need to have the `UDP` port open for voice chat to work. It's different from `TCP` ports, that are used by Minecraft servers. Plasmo Voice won't work on your server if you are using TCPShield or a similar proxy for DDOS protection because all the UDP ports are closed. It works fine on servers with DDOS protection though, like OVH Game that we are using. 

Plasmo Voice works on Bungee, Waterfall, or Velocity, you just need to install it on the backend servers with different UDP ports for each one of them. However, if you are using Bungee to hide the IP, you shouldn't use Plasmo Voice, because it will expose the IP of the backend servers. In that case, you can set up a separate proxy for Plasmo Voice on a different server. Check out this guide: [https://github.com/plasmoapp/plasmo-voice/wiki/How-to-Setup-Proxy](https://github.com/plasmoapp/plasmo-voice/wiki/How-to-Setup-Proxy)


Some server hosters require you to bind the voice chat to a specific IP address. You can do that by changing `ip` in the config. Don't touch it if you're not sure, try it only if it doesn't work without it. 

If you installing this plugin on Aternos, then check out this guide: https://support.aternos.org/hc/en-us/articles/360019336497-Installing-Voice-Chat-Mods

It was made for a different mod, but it works the same for Plasmo Voice. Basically, you need to set the voice chat port to the same port your server uses. 

# Installing

Download [Plasmo Voice Server](https://www.spigotmc.org/resources/plasmo-voice-server.91064/), drop it into your `plugins` folder, and restart the server. 

If you see `[PlasmoVoice] Voice UDP server started on /ip:port` message in the console, then everything is fine and the voice chat should work.

If after a while connection disappears, that probably means that the port is already occupied, or you need to bind a specific IP address. Try specifying IP address of your server in the config and/or changing the port to the same one used by your Minecraft server. If none of this helps, then ask your hosting provider for help.

# Config

```yml
udp:
  ip: 0.0.0.0
  port: 60606

# Supported sample rates:
# 8000
# 12000
# 24000
# 48000
sample_rate: 48000

# Voice distance
distances:
  - 8
  - 16
  - 24
# Default voice distance
# If 0 distance will be first element from distances
default_distance: 16

# Max priority distance
# 0 = infinite
max_priority_distance: 0

# Example:
# Voice distance is 16
# Fade distance will be 16/8=2
# Should be int >= 1
fade_divisor: 8
priority_fade_divisor: 8

disable_voice_activation: false

messages:
  prefix: "&6[Plasmo Voice]&7"
  list: "Clients ({count}/{online_players}): {players}"
  player_not_found: "Player not found"
  muted: "%s muted"
  not_muted: "%s not muted"
  unmuted: "%s unmuted"
  muted_list: "Muted players:"
  muted_list_entry: "&7&l{player}&7, expires: {expires}. Reason: {reason}"
  muted_list_empty: "No players are muted"
  mute_expires_format: "yyyy.MM.dd 'at' HH:mm:ss"
  mute_expires_never: "never"
  player_muted_perm: "You've been permanently muted in voice chat. Reason: {reason}"
  player_muted: "You've been muted in voice chat {duration}. Reason: {reason}"
  mute_no_reason: "not specified"
  mute_durations:
    seconds: "for %s sec"
    minutes: "for %s min"
    hours: "for %s h"
    days: "for %s d"
    weeks: "for %s w"
  reconnect_sent: "Reconnect packet sent"
  reloaded: "Config reloaded"

  help:
    mute: "Usage: /vmute <player> [duration] [reason]"
    unmute: "Usage: /vunmute <player>"

# do not touch
config_version: 1.0.1
```