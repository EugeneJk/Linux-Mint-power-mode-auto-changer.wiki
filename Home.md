# Power Mode Auto Changer

**Power Mode Auto Changer** is a lightweight utility for Linux Mint that **automatically switches power modes (profiles)** depending on whether the system is running on AC or battery power. It provides both a command-line interface and an interactive text-mode configurator, allowing users to define preferred power profiles and notifications for each state.

**Power Mode Auto Changer** ensures seamless switching between performance, balanced, and power-saving modes, improving system efficiency and extending battery life without manual intervention.

## Installation

**Recommended** — from release package:

Download the latest .deb package from the Releases section.

Install it either via GUI (double-click the downloaded package) or from the command line:
```
sudo apt install ./power-mode-auto-changer_<version>.deb
```

After installation, a new settings menu entry "Power Mode Auto Changer" will appear.

This entry launches the interactive text-mode configurator, or the configuration can be run directly from the terminal using:
```
power-mode-auto-changer --configure
```

## Usage

Command-line syntax:
```
power-mode-auto-changer [ACTION] [OPTIONS]

Actions:
--status Show the current service and power mode status.
--configure Run interactive configuration.
--help Show help message (default).
--version Show program version.

Options:
--lang=ru Force Russian language.
--lang=en Force English language.
--from-menu Enable exit confirmation when launched from the desktop menu.

Examples:
power-mode-auto-changer
power-mode-auto-changer --status
power-mode-auto-changer --configure
power-mode-auto-changer --help
power-mode-auto-changer --version
power-mode-auto-changer --status --lang=ru
```

### Notes
Only one action may be specified.

If no action is specified, `--help` is used by default.

Configuration is interactive.

Notification text can be entered in any language.

## Interactive Configuration

When launched, the interactive configurator guides through setting power modes separately for AC and battery power.

For each power source:

Select the desired power mode:
```
1 - Power saver
2 - Balanced
3 - Performance
q - Quit
```

Confirm the selection.

Enter notification text to display when the mode is activated, or press Enter to accept the default. Text can be in any language.

Finally, users can choose whether to enable automatic power mode synchronization at system startup.

After completing the configuration, all settings are saved and will be applied automatically based on power source changes.