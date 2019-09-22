File syncing should happen in the background and should require as little user interaction as possible. To simplify this, the GUI includes an option to automatically start Maestral on login.

This can also be done for the daemon only, by registering it with `launchd` on macOS or `systemd` on most Linux platforms. This can be done as follows:

## Linux (systemd)

Create the following file in "~/.local/share/systemd/user/maestral.service"

```ini
[Unit]
Description=Maestral daemon

[Service]
Type=notify
NotifyAccess=exec
ExecStart=/home/samschott/.local/bin/maestral start --foreground
ExecStop=/home/samschott/.local/bin/maestral stop

[Install]
WantedBy=default.target
```
To activate load the systemd service, run the following in your console:
```shell
systemctl --user daemon-reload
```

This will start the maestral daemon with your default account on the next login. To sync a different account, use "maestral start --foreground --config-name CONFIG" instead and rename the service file accordingly.

Maestral plays nicely with systemd. This means that it will notify systemd of its status while it is running and send log output to the journal. However, this requires the installation of additional Python packages (see the [Installation Requirements](https://github.com/SamSchott/maestral-dropbox/wiki/Installation-Requirements#systemd-integration)).

## macOS (launchd)

Create the following XML "plist" file and copy it to "~/Library/LaunchAgents/com.maestral.daemon.plist".

```plist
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
		<string>maestral start --foreground</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
</dict>
</plist>
```

This will start the maestral daemon with your default account on the next login. To sync a different account, use "maestral start --foreground --config-name CONFIG" instead and replace "com.maestral.daemon" with a different string in both the file content and name.