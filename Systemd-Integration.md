File syncing should happen in the background and should require as little user interaction as possible. To simplify this, the GUI includes an option to automatically start on login. On macOS, this will create an appropriate launchd service which will show up as a "Login item" in System Preferences. On Linux, this will create an appropriate ".desktop" entry.

It is possible to achieve similar functionality for the daemon only, by manually registering it with `launchd` on macOS or `systemd` on most Linux platforms. For Maestral to fully support `systemd` integration, you will have to install it with the systemd option: `pip install -U maestral[systemd]`. 

## Linux (systemd)

Create a ".service" file at "~/.local/share/systemd/user/maestral.service", for example:

```ini
[Unit]
Description=Maestral daemon
Documentation = "https://github.com/SamSchott/maestral-dropbox/wiki"

[Service]
Type=notify
NotifyAccess=exec
ExecStart=/usr/bin/maestral start -f
ExecStop=/usr/bin/maestral stop
RestartSec = 1
Restart = on-failure
WatchdogSec = 30s

[Install]
WantedBy=default.target
```

On your next login, the maestral daemon will be started automatically. To sync a different account, configure it first and use "maestral start --foreground --config-name CONFIG" instead (and rename the service file accordingly).

Maestral plays nicely with systemd. This means that it will notify systemd of its status while it is running and send log output to the journal. However, this requires the installation of additional Python packages (see the [Installation Requirements](https://github.com/SamSchott/maestral-dropbox/wiki/Installation-Requirements#systemd-integration)).

## macOS (launchd)

Create the following XML "plist" file and copy it to "~/Library/LaunchAgents/com.maestral.daemon.plist".

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Label</key>
	<string>com.maestral.daemon</string>
	<key>ProcessType</key>
	<string>Interactive</string>
	<key>ProgramArguments</key>
	<array>
		<string>maestral start -f</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
</dict>
</plist>
```

This will start the maestral daemon with your default account on the next login. To sync a different account, use "maestral start --foreground --config-name CONFIG" instead and replace "com.maestral.daemon" with a different string in both the file content and name.