```
cd C:\Users\pc-name\AppData\Local\Android\Sdk\emulator 
emulator.exe -avd Nexus_7_API_23 -writable-system
adb root
adb remount
adb shell
cd system/etc
cat hosts

echo "172.20.23.94 bulu.com" >> hosts
```