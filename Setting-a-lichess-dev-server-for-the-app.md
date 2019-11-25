Use directly the guide found in lila wiki: https://github.com/ornicar/lila/wiki/Lichess-Development-Onboarding


# Settings /etc/hosts on android emulator

On OSX, you probably need to have this env vars set for this to work:

```
export ANDROID_SDK=$HOME/Library/Android/sdk
export PATH=$ANDROID_SDK/emulator:$ANDROID_SDK/tools:$PATH
```

Push a host file to emulator:

```
$ emulator -avd <avdname> -writable-system
$ adb root
$ adb remount
$ adb push <local>/hosts /etc/hosts
```

Check it is working:

```
$ adb shell
$ ping lilahost.local
```
