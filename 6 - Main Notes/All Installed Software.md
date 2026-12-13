
2026-02-09  05:02 am

Tags: [[Tracking]], [[Customization]], [[Productivity]]

---
# All Installed Software

This is a list of all of my installed software in case my laptop breaks/gets stolen and I need to install them again.

# Linux (Ubuntu 22.04 LTS)

## Apps

- Tweaks
- Cisco packet tracer
- Gparted live iso file
- Localsend
- Super productivity
- Obsidian
- Brave browser
- Foliate
- Visual studio code
- Git
- VLC
- Only office
- Picard
- Signal
- Gromit-mpx
- Pulse audio
- Extensions
- Grub customizer
- Htop
- Elegant-mojave-window Grub theme
- Balena etcher
- Themes: Nordic polar and Nordic darker (v40)
- Rmpc
- Shotwell
- Tlp
- Zen browser
- Handbrake
- Kamoso
- Anydesk
- Blanket
- Aqloss
- Flathub
- Plocate

## Gnome Extensions

- Blur my shell
- Color picker
- Dash to dock
- Rounded window corners
- Tiling shell
- Places status indicator
- User themes
- Workspace indicator

### Scripts

### Custom keyboard shortcuts

| Name            | Command                                        | Shortcut                  | Script                                    |
| --------------- | ---------------------------------------------- | ------------------------- | ----------------------------------------- |
| Shutdown system | gnome-session-quit --power-off                 | shift + super + backspace |                                           |
| Restart system  | reboot                                         | super + backspace         |                                           |
| Suspend system  | bash -c "systemctl suspend -i"                 | shift + super + s         |                                           |
| Toggle cursor   | /home/YOURUSERNAME/.local/bin/toggle_cursor.sh | alt + c                   | [toggle_cursor.sh]([[Terminal Commands]]) |
| Gromit draw     | gromit-mpx --toggle                            | f12                       |                                           |


### Custom scripts

#### theme.sh

```bash
#!/bin/bash

MODE=$1

if [ "$MODE" = "dark" ]; then
    # Dark mode settings
    gsettings set org.gnome.desktop.interface gtk-theme 'Nordic-bluish-accent-v40'
    gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
    gsettings set org.gnome.shell.extensions.user-theme name 'Nordic-bluish-accent-v40'
    gsettings set org.gnome.desktop.wm.preferences theme 'Nordic-bluish-accent-v40'
    gsettings set org.gnome.desktop.background picture-uri "file:///home/steven/Media/pictures/theme/night.png"
    gsettings set org.gnome.desktop.background picture-uri-dark "file:///home/steven/Media/pictures/theme/night.png"
    gsettings set org.gnome.desktop.screensaver picture-uri "file:///home/steven/Media/pictures/theme/night.png"
    gsettings set org.gnome.desktop.interface icon-theme 'Yaru-blue-dark'
    neofetch
    wal -i ~/Media/pictures/wallpapers/nord-shapes.png

elif [ "$MODE" = "light" ]; then
    # Light mode settings
    gsettings set org.gnome.desktop.interface gtk-theme 'Nordic-Polar-v40'
    gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
    gsettings set org.gnome.shell.extensions.user-theme name 'Nordic-Polar-v40'
    gsettings set org.gnome.desktop.wm.preferences theme 'Nordic-Polar-v40'
    gsettings set org.gnome.desktop.background picture-uri "file:///home/steven/Media/pictures/theme/day.jpg"
    gsettings set org.gnome.desktop.background picture-uri-dark "file:///home/steven/Media/pictures/theme/day.jpg"
    gsettings set org.gnome.desktop.screensaver picture-uri "file:///home/steven/Media/pictures/theme/day.jpg"
    gsettings set org.gnome.desktop.interface icon-theme 'Yaru-blue-dark'
    neofetch
    wal -i ~/Media/pictures/wallpapers/snow-mountain-v4.jpg

elif [ "$MODE" = "neon" ]; then
    # Dark mode settings
    gsettings set org.gnome.desktop.interface gtk-theme 'Nordic-darker-v40'
    gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
    gsettings set org.gnome.shell.extensions.user-theme name 'Nordic-darker-v40'
    gsettings set org.gnome.desktop.wm.preferences theme 'Nordic-darker-v40'
    gsettings set org.gnome.desktop.background picture-uri "file:///home/steven/Media/pictures/theme/cnight.png"
    gsettings set org.gnome.desktop.background picture-uri-dark "file:///home/steven/Media/pictures/theme/cnight.png"
    gsettings set org.gnome.desktop.screensaver picture-uri "file:///home/steven/Media/pictures/theme/cnight.png"
    gsettings set org.gnome.desktop.interface icon-theme 'Yaru-blue-dark'
    neofetch
    wal -i ~/Media/pictures/theme/cnight.png

elif [ "$MODE" = "nord" ]; then
    # Dark mode settings
    gsettings set org.gnome.desktop.interface gtk-theme 'Nordic-darker-v40'
    gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
    gsettings set org.gnome.shell.extensions.user-theme name 'Nordic-darker-v40'
    gsettings set org.gnome.desktop.wm.preferences theme 'Nordic-darker-v40'
    gsettings set org.gnome.desktop.background picture-uri "file:///home/steven/Media/pictures/theme/nord.png"
    gsettings set org.gnome.desktop.background picture-uri-dark "file:///home/steven/Media/pictures/theme/nord.png"
    gsettings set org.gnome.desktop.screensaver picture-uri "file:///home/steven/Media/pictures/theme/nord.png"
    gsettings set org.gnome.desktop.interface icon-theme 'Yaru-blue-dark'
    neofetch
    wal -i ~/Media/pictures/theme/nord.png

else
    echo "Usage: $0 {light|dark|neon|nord}"
    exit 1

fi
```


#### apply-scheduled-theme.sh

```bash
#!/bin/bash
LIGHT_MODE_START_HOUR=6
NORD_MODE_START_HOUR=18

currentHour=$(date +%H)

if [ "$currentHour" -ge "$LIGHT_MODE_START_HOUR" ] && [ "$currentHour" -lt "$NORD_MODE_START_HOUR" ]; then
    ~/theme.sh light
else
    ~/theme.sh nord
fi
```


#### theme@.service

```bash
[Unit]
Description=Apply %i theme

[Service]
Type=oneshot
ExecStart=%h/theme.sh %i
```


#### theme-login.service

```bash
[Unit]
Description=Apply correct theme on login

[Service]
Type=oneshot
ExecStart=%h/.local/bin/apply-scheduled-theme.sh

[Install]
WantedBy=default.target
```


#### theme-light.timer

```bash
[Unit]
Description=Trigger light theme at 06:00

[Timer]
OnCalendar=*-*-* 06:00:00
Persistent=true
Unit=theme@light.service

[Install]
WantedBy=timers.target
```


#### theme-nord.timer

```bash
[Unit]
Description=Trigger nord theme at 18:00

[Timer]
OnCalendar=*-*-* 18:00:00
Persistent=true
Unit=theme@nord.service

[Install]
WantedBy=timers.target
```

```bash
chmod +x ~/.local/bin/apply-scheduled-theme.sh
chmod +x ~/theme.sh

systemctl --user daemon-reload
systemctl --user enable --now theme-light.timer
systemctl --user enable --now theme-nord.timer
systemctl --user enable --now theme-login.service

loginctl enable-linger steven
```


#### battery-alert.sh

```bash
#!/bin/bash

export DISPLAY="${DISPLAY:-:0}"
export DBUS_SESSION_BUS_ADDRESS="${DBUS_SESSION_BUS_ADDRESS:-unix:path=/run/user/$(id -u)/bus}"

HIGH_THRESHOLD=80  # Alert to unplug
LOW_THRESHOLD=40   # Alert to plug in
ALERT_SOUND="/usr/share/sounds/freedesktop/stereo/alarm-clock-elapsed.oga"
ALERT_SECONDS=2    # Stop the alert sound after this many seconds
LOW_REPEAT_SECONDS=300  # Repeat the low battery alert this often

# Flags to prevent repeated alerts
high_alert_sent=false
last_low_alert=0

while true; do
    battery_info=$(upower -i $(upower -e | grep BAT))
    battery_level=$(echo "$battery_info" | grep percentage | awk '{print $2}' | tr -d '%')
    status=$(echo "$battery_info" | grep state | awk '{print $2}')

    # --- Alert to unplug at high threshold ---
    if [ "$status" = "charging" ] && [ "$battery_level" -ge "$HIGH_THRESHOLD" ]; then
        if [ "$high_alert_sent" = false ]; then
            notify-send --urgency=critical "🔋 Battery Alert" "Battery is at ${battery_level}%. Please unplug to protect battery health."
            timeout "$ALERT_SECONDS" paplay "$ALERT_SOUND"
            high_alert_sent=true
        fi
    else
        # Reset the high alert flag once it goes below the threshold
        if [ "$battery_level" -lt "$HIGH_THRESHOLD" ]; then
            high_alert_sent=false
        fi
    fi

    # --- Alert to plug in at low threshold (repeats) ---
    if [ "$status" = "discharging" ] && [ "$battery_level" -le "$LOW_THRESHOLD" ]; then
        now=$(date +%s)
        if [ $(( now - last_low_alert )) -ge "$LOW_REPEAT_SECONDS" ]; then
            notify-send --urgency=critical "⚠️ Battery Low" "Battery is at ${battery_level}%. Please plug in your charger."
            timeout "$ALERT_SECONDS" paplay "$ALERT_SOUND"
            last_low_alert=$now
        fi
    else
        # Reset once it goes above the threshold
        if [ "$battery_level" -gt "$LOW_THRESHOLD" ]; then
            last_low_alert=0
        fi
    fi

    sleep 60
done
```

Restart `battery-alert.sh` after changes:

```bash
pkill -f battery-alert.sh
nohup ~/battery-alert.sh >/dev/null 2>&1 &
pgrep -af battery-alert.sh
```


#### water_reminder.sh

```bash
#!/usr/bin/env bash

DISPLAY="${DISPLAY:-:0}"
DBUS_SESSION_BUS_ADDRESS="${DBUS_SESSION_BUS_ADDRESS:-unix:path=/run/user/$(id -u)/bus}"
export DISPLAY
export DBUS_SESSION_BUS_ADDRESS

# Water reminders: hourly 7am-1pm, every 2 hours 1pm-11pm (11pm covered by bedtime alert)
WATER_HOURS=(7 8 9 10 11 12 13 15 17 19 21)
WATER_POPUP_MS=3000

# Epoch of the next occurrence of a given HH:MM
next_epoch() {
    local t
    t=$(date -d "today $1:00" +%s)
    [ "$t" -le "$(date +%s)" ] && t=$(date -d "tomorrow $1:00" +%s)
    echo "$t"
}

while true; do
    NOW=$(date +%s)

    # 22:30 wind down
    NEXT=$(next_epoch "22:30")

    # 23:00 bedtime
    T=$(next_epoch "23:00")
    [ "$T" -lt "$NEXT" ] && NEXT=$T

    # Water reminders
    for h in "${WATER_HOURS[@]}"; do
        T=$(next_epoch "$(printf '%02d:00' "$h")")
        [ "$T" -lt "$NEXT" ] && NEXT=$T
    done

    sleep $(( NEXT - NOW ))

    HOUR=$(date +%-H)
    MINUTE=$(date +%-M)

    if [ "$HOUR" -eq 22 ] && [ "$MINUTE" -eq 30 ]; then
        notify-send --urgency=critical --icon="dialog-information" "Notice" "Start winding down for sleep. Log on Obsidian and do your night routine."
        paplay /usr/share/sounds/freedesktop/stereo/complete.oga
    elif [ "$HOUR" -eq 23 ] && [ "$MINUTE" -eq 0 ]; then
        notify-send --urgency=critical --icon="dialog-information" "Bedtime" "Stop what you're doing and go to sleep now."
        paplay /usr/share/sounds/freedesktop/stereo/bell.oga
    elif [ "$MINUTE" -eq 0 ] && [[ " ${WATER_HOURS[*]} " == *" $HOUR "* ]]; then
        notify-send --urgency=low --expire-time="$WATER_POPUP_MS" --hint=int:transient:1 --icon="dialog-information" "Reminder" "Drink water"
        paplay /usr/share/sounds/freedesktop/stereo/message.oga
    fi
done
```


#### water-reminder.service

```bash
[Unit]
Description=Water Drink Reminder
After=graphical-session.target
PartOf=graphical-session.target

[Service]
Type=simple
ExecStart=%h/.local/bin/water_reminder.sh
Restart=on-failure
RestartSec=5
Environment=DISPLAY=:0

[Install]
WantedBy=graphical-session.target
```

restart `water-reminder` when there are changes:

```bash
chmod +x ~/.local/bin/water_reminder.sh
systemctl --user restart water-reminder.service
systemctl --user status water-reminder.service
```


#### toggle-recorder.sh

```bash
#!/bin/bash
PID=$(pgrep -f "ffmpeg -f x11grab")

if [ -n "$PID" ]; then
    kill -2 $PID
    notify-send "Screen Recorder" "Recording saved to Screencasts folder."
else
    # Automatically detects your active resolution (e.g., 1366x768, 2560x1440)
    RESOLUTION=$(xdpyinfo | grep dimensions | awk '{print $2}')
    
    notify-send "Screen Recorder" "Recording started..."
    
    # Uses the detected resolution and system DISPLAY variable dynamically
    ffmpeg -f x11grab -video_size "$RESOLUTION" -i "$DISPLAY" -c:v libx264 -pix_fmt yuv420p 
    ~/Screencasts/recording_$(date +%Y%m%d_%H%M%S).mp4 & # Change to correct file path
fi
```


---

# Windows 11

### Apps

- Brave browser
- Discord
- Flow launcher
- Git
- Minibin
- Office setup
- Only office
- Propresenter 6
- Visual studio
- Visual studio code
- Wind hawk

### Fonts (for pp6)

- Analogist
- Bebas kai
- DM serif text
- Fugaz one
- Goldman
- Orbitron
- Racing sans one
- Goudy titling w05 bold
- Gyahegi
- IM fell english
- Jet brains mono
- La obrige
- Redland
- Salih kizilkaya sk zweig

### Drivers (Acer Aspire 3 15)

- Airplane mode
- APP Base
- Audio console
- Realtek
- Bluetooth MTK
- Chipset AMD
- DES driver
- Fingerprint
- LAN realtek
- Wireless LAN MTK
