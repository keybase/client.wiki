## Environments

An environment consists of:

* Home directory
* Server URL (API)
* Launchd label
* Other flags (like debug)

The default home directory for an environment is is: `~/Library/Application Support/Keybase/{LaunchdLabel}`. 

## Launchd

[KBLaunchCtl](https://github.com/keybase/client/blob/master/osx/Keybase/System/KBLaunchCtl.m) creates the launchd.plist(s) for an environment.

### keybased

The keybased executable is included in `/Applications/Keybase.app/Contents/MacOS/keybased`. A benefit of this approach is that when a user drags the app bundle to `/Applications` they are also installing (and upgrading) keybased.

For example, the launchd plist installed for keybase localhost (debug) environment is:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>	
	<key>Label</key>
	<string>keybase.localhost.keybased</string>
	<key>ProgramArguments</key>
	<array>
		<string>/Applications/Keybase.app/Contents/MacOS/keybased</string>
		<string>-H</string>
		<string>/Users/gabe/Library/Application Support/Keybase/keybase.localhost.keybased</string>
		<string>-s</string>
		<string>http://localhost:3000</string>
		<string>-d</string>
	</array>
        <key>KeepAlive</key>
	<true/>
	<key>StandardErrorPath</key>
	<string>/Users/gabe/Library/Logs/Keybase/keybase.localhost.keybased.err</string>
	<key>StandardOutPath</key>
	<string>/Users/gabe/Library/Logs/Keybase/keybase.localhost.keybased.log</string>
</dict>
</plist>
```

I think its a good idea to use the launchd label as the identifier for logs, home, etc. so its clear where keybased state is located.

Current built-in environments are configured in [KBEnvironment](https://github.com/keybase/client/blob/master/osx/Keybase/System/KBEnvironment.m).

Keybase could be installed via a package or homebrew then the keybased binary might live somewhere else. (Whether to use OSX app conventions or unix conventions for the home directory is a question here?)

If Keybase was installed via homebrew or package, the plist might look like:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>	
	<key>Label</key>
	<string>keybase.keybased</string>
	<key>ProgramArguments</key>
	<array>
		<string>/usr/local/bin/keybased</string>
		<string>-H</string>
		<string>/Users/gabe/</string>
		<string>-s</string>
		<string>https://api.keybase.io:443</string>
	</array>
        <key>KeepAlive</key>
	<true/>
	<key>StandardErrorPath</key>
	<string>/Users/gabe/Library/Logs/Keybase/keybase.keybased.err</string>
	<key>StandardOutPath</key>
	<string>/Users/gabe/Library/Logs/Keybase/keybase.keybased.log</string>
</dict>
</plist>
```

It's appropriate to specify `~/Library/Logs/Keybase` as the base directory for logging so it appears in the Console.app.

### Multiple Environments

Environments are setup so you can have many set up and running at once, hitting different API servers and using different home directories at once. In debug mode, when the Keybase.app starts up it will ask which environment you want to connect to. A special "Manual" environment is included so if you are running the keybased client manually from source (not through launchd), you can connect to that as well.

![Choose Env](https://dl-web.dropbox.com/get/Apps/Glui/2015-04-10%20at%203.14%20PM%20(1).png?_subject_uid=24530&w=AAA36Skjzlc0yBO7JTaDaMVuSBUGss_UIauMzv739f3EMw)

## Keybase CLI

The keybase command line client is located in the app bundle at `/Applications/Keybase.app/Contents/SharedSupport/bin/keybase` and is symlinked to `/usr/local/bin/`. This is consistent with how apps work, such as SublimeText and the `subl` command.

