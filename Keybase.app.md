# OSX

## Environments

An environment consists of:

* Home directory
* Host name
* Launchd label
* Other flags (like debug)

Current built-in environments are configured in [KBEnvironment]. (https://github.com/keybase/client/blob/master/osx/Keybase/System/KBEnvironment.m). At some point, we might want the ability to add environments.

The default home directory for an environment is is: `~/Library/Application Support/Keybase/{LaunchdLabel}`. 

## Launchd

### keybased

[KBLaunchCtl](https://github.com/keybase/client/blob/master/osx/Keybase/System/KBLaunchCtl.m) creates the launchd.plist for an environment.

The keybased executable is included in `/Applications/Keybase.app/Contents/MacOS/keybased`. A benefit of this approach is that when a user drags the app bundle to `/Applications` they are also installing (and upgrading) keybased.

For example, the launchd plist installed for localhost environment is:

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

Keybase could be installed via a package or homebrew then the keybased binary might live somewhere else. Also the home directory could match the users home directory instead of `~/Library/Application Support/Keybase/{LaunchdLabel}`. (Whether to use OSX app conventions or unix conventions is a question here?)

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

## Keybase CLI

The keybase command line client is located in the app bundle at `/Applications/Keybase.app/Contents/SharedSupport/bin/keybase` and is symlinked to /usr/local/bin/. This is consistent with how apps work, such as SublimeText and the `subl` command.

