## Common
1. Install Rust: `curl https://sh.rustup.rs -sSf | sh`

## Android
1. Install dependencies
```
sudo apt install android-sdk
sudo apt install openjdk-8-jdk
```
2. Since there's likely multiple Java versions installed, choose Java 8
```
sudo update-alternatives --set java /usr/lib/jvm/jdk1.8.0_**version**/bin/java
```
3. Accept Android SDK licenses
```
cd /usr/lib/
```
4. Add the following to bottom of ~/.bashrc
```
export ANDROID_HOME="/usr/lib/android-sdk"
export PATH="$PATH:$ANDROID_HOME"
export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"
```
5. Restart the TeamCity agent to pick up the new environment variables
```
cd /var/lib/TeamCity/agent/bin
./agent.sh stop
./agent.sh start
```
----

**TODO**