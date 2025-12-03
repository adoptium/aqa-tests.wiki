<details>
  <summary><strong>Section 1: Introduction</strong></summary>

Some Text To Go Here!

</details>

<details>
  <summary><strong>Section 2: Installation</strong></summary>

# Setting Up and Building the Corretto Arctic Project

This guide provides step-by-step instructions for setting up your environment, downloading and installing an appropriate Temurin JDK 17 binary, configuring environment variables, and building the Corretto Arctic project from the command line.

## Prerequisites

-   A Git client installed on your system.
-   Administrative privileges (where necessary).

----------

## Step 1: Clone the Repository

To get started, clone the GitHub repository to your local machine. Open a terminal and run:

```sh
git clone https://github.com/corretto/arctic.git
cd arctic

```

This command downloads the repository and navigates into the `arctic` directory.

----------

## Step 2: Download and Install Temurin JDK 17

The Temurin JDK 17 binary needs to be installed for your platform. Below are instructions for Linux, Windows, and macOS.

### Linux

```sh
curl -L -o temurin.tar.gz "https://api.adoptium.net/v3/binary/latest/17/ga/linux/x64/jdk/hotspot/normal/eclipse"
tar -xzf temurin.tar.gz
mv jdk-* temurin-jdk17

```

### Windows (PowerShell)

```powershell
Invoke-WebRequest -Uri "https://api.adoptium.net/v3/binary/latest/17/ga/windows/x64/jdk/hotspot/normal/eclipse" -OutFile "temurin.zip"
Expand-Archive -Path "temurin.zip" -DestinationPath "temurin-jdk17"

```

### macOS

```sh
curl -L -o temurin.tar.gz "https://api.adoptium.net/v3/binary/latest/17/ga/mac/x64/jdk/hotspot/normal/eclipse"
tar -xzf temurin.tar.gz
mv jdk-* temurin-jdk17

```

----------

## Step 3: Configure Environment Variables

### Linux/macOS

In the shell, set the environment variables for JAVA_HOME & PATH
```sh
export JAVA_HOME=$(pwd)/temurin-jdk17
export PATH=$JAVA_HOME/bin:$PATH

```

Apply the changes:

```sh
source ~/.bashrc  # or source ~/.zshrc

```

### Windows (PowerShell)

```powershell
$env:JAVA_HOME = "$(Get-Location)\temurin-jdk17"
$env:Path += ";$env:JAVA_HOME\bin"

```

To make these changes permanent, update the system environment variables manually:

1.  Open **System Properties** > **Advanced** > **Environment Variables**.
2.  Add a new variable `JAVA_HOME` pointing to the extracted `temurin-jdk17` folder.
3.  Append `%JAVA_HOME%\bin` to the `Path` variable.

----------

## Step 4: Verify Java Installation

Confirm that the correct JDK version is installed:

```sh
java -version

```

The output should indicate JDK 17 from Eclipse Temurin:

```
openjdk version "17.0.x" 202x-xx-xx

```

----------

## Step 5: Build the Project with Gradle

Navigate to the project root directory:

```sh
cd ..  # Move to the project root

```

Run the Gradle build command:

```sh
./gradlew build  # Linux/macOS

```

```powershell
.\gradlew.bat build  # Windows

```

This will download dependencies and build the project.

----------

## Conclusion

You have successfully cloned the repository, installed the Temurin JDK 17, set up environment variables, and built the project using Gradle. The built Arctic.jar should be in the build/Jars subdirectory of the base arctic directory

</details>

<details>
  <summary><strong>Section 3: Configuration</strong></summary>

In order to successfully "Record" and "Playback", on some platforms require OS Permission settings to enable screen capture and mouse interaction:
* MacOS:
  - System Settings -> Privacy and Security -> Accessibility : 
    - Add both "Terminal" and "Java" (selecting your jdk Contents/Home/bin/java). Then restart your machine.

</details>

<details>
  <summary><strong>Section 4: Recording A Test</strong></summary>

## Making an Arctic recording

1. Start "Test case" and ensure in center of the screen. **Note:** _If you are running tests using the JTharness on Windows, that you can ensure repeatable ordered test execution for multi-tests by specifying the JVM system property -Dmultitest.testcaseOrder=sorted_
2. Start Arctic "recorder" CLI
```sh
java -jar build/jars/Arctic.jar -r
```
3. The first time this is run it will just generate the "recording.properties" file, edit this to adjust these recommended values:
```sh
arctic.common.repository.json.path = ./arctic_tests
arctic.recorder.pre.init.timings.startDelayMs = 500
arctic.recorder.pre.init.timings.scDelayMs = 500
arctic.recorder.pre.firstSc.delay = 500
```

NOTE: If running from a Mac, you will probably need to change the Arctic "modifier" keys to avoid clash with Mac's suspend process cmd, eg.change to "Ctrl-Shift" (keys ref: https://github.com/kwhat/jnativehook/blob/2.2/src/main/java/com/github/kwhat/jnativehook/keyboard/NativeKeyEvent.java):
```sh
# Ctrl-Shift
arctic.recorder.control.jnh.modifiers = 29, 42
```

then re-run to actually start recording

4. Workbench window should now have been opened and sent to "background" behind your test case
5. Move "Shade" to the side out of "Workbench"
6. Tell Arctic CLI the group and test case name : **test start mytests test1**
7. Select Arctic "workbench" window as focus
8. Start recording : \<Modifiers\>-Z
9. Interact with test case and take screen shots at appropriate check points... : \<Modifiers\>-X
10. On completion of interaction, stop recording : \<Modifiers\>-Z
11. Quit Arctic recorder CLI : "Quit"
12. The recordings will be saved under: ./arctic_tests/default/<group_name>/<test_name>

</details>

<details>
  <summary><strong>Section 5: Playing Back A Test Manually (non-RMI mode)</strong></summary>

1. Start "Test case" initial window and ensure in center of the screen
2. Start Arctic "player" CLI
```sh
java -Darctic.logLevel=TRACE -jar build/jars/Arctic.jar -p
```
3. The first time this is run it will just generate the "player.properties" file, edit this to adjust these recommended values:
```sh
arctic.common.repository.json.path = ./arctic_tests
# Some slower systems need lower strict pixel confidence
arctic.player.backend.sc.pixel.confidence.min = 0.5
# Fuzzy check RGB component tolerance needs relaxing slightly to be reliable
arctic.player.backend.sc.pixel.fuzzy.tolerance = 12
# Screenshot delays need slight increase for slower systems
arctic.player.pre.firstTestDelay.wait = 500
arctic.player.pre.scValidator.wait.focus = 500
```
then re-run to actually start playback

4. Workbench window should now have been opened and sent to "background" behind your test case
5. Tell Arctic CLI to start "playing" your group and test case : **test start mytests test1**
6. Arctic will now interact in "real time" with the test case window using the recordings and verify the screenshots
7. If all is successful Arctic CLI will output the following. "Unconfirmed" means no manual human check has been performed on the playback:
```sh
FINISHED: mytests:test1 with UNCONFIRMED
```
8. To manually confirm the test run, type command:
```sh
test finish mytests test1 true
```
9. If some error/failure/missmatch has occurred during playback message like the following will appear:
```sh
FINISHED: mytests:test1 with ABORTED
```
In this situation you can debug the problem using the "sc review" command in the CLI, this will open the failed screen review window, pressing the ">>" icon repeatedly can be used to visually see what differs between the "current" image and the "recorded" image.
If the additional bottom left checkboxes are enabled, you can view the "strict/fuzzy/cluster" difference images which will show the areas that fail the "strict/fuzzy/cluster" comparison, the top row checkboxes can also be enabled to show "strict/fuzzy/cluster" "hints":

![Screenshot 2025-03-19 at 10 00 52](https://github.com/user-attachments/assets/4c40dfa5-b8b3-4663-ab51-f323e7394bc8)

10. Quit Arctic recorder CLI : "Quit"
11. The failed playback images are saved to folder "failures/mytests/test1"

</details>

<details>
  <summary><strong>Section 6: Playing Back A Test via Scripting or RMI mode</strong></summary>

## Automated Arctic Playback

The Arctic CLI can be started in local RMI mode using local loopback RMI, this enables CLI commands to be posted via RMI to the CLI.

To enable RMI local mode only:

1. Edit player.properties:
```sh
arctic.common.repository.json.path = ./arctic_tests
arctic.common.cmd.rmi.enabled = local_only
arctic.common.cmd.console.enabled = false  # NOTE: missing ".enabled" in default property name!
arctic.player.confirmation.mode = false    # Test passes after successful playback without need for manual "confirmation"
```

**arctic.player.confirmation.mode** must be "false" if no async confirmation detection is being performed, ie.Arctic post-processing will commence after the playback has completed with status being "UNCONFIRMED".

**arctic.player.confirmation.mode** must be "true" if async confirmation detection is being performed, eg.via a test harness "observer" which sends a "test finish" command. Arctic processing will remain "RUNNING"/"STARTING" until async observer confirmation has been received, after which the status will become "CONFIRMED" and post-processing then completes.

2. Script to playback an example "mytests/test1":
```sh
testgroup="mytests"
testcase="test1"

echo "Starting player in background with RMI..."
java -Darctic.logLevel=TRACE -jar build/jars/Arctic.jar -p &
rc=$?
if [[ $rc -ne 0 ]]; then
   echo "Unable to start Arctic player, rc=$rc"
   exit $rc
fi

# Allow 3 seconds for RMI server to start...
sleep 3

java -jar build/jars/Arctic.jar -c test start "${testgroup}" "${testcase}"
rc=$?
if [[ $rc -ne 0 ]]; then
   echo "Unable to start playback for testcase ${testgroup}/${testcase}, rc=$rc"
   exit $rc
fi

sleep 3
result=$(java -jar build/jars/Arctic.jar -c test list ${testgroup}/${testcase})
rc=$?
status=$(echo $result | tr -s ' ' | cut -d' ' -f2)
echo "==>" $status
while [[ $rc -eq 0 ]] && { [[ "$status" == "RUNNING" ]] || [[ "$status" == "STARTING" ]]; };
do
  sleep 3
  result=$(java -jar build/jars/Arctic.jar -c test list ${testgroup}/${testcase})
  rc=$?
  status=$(echo $result | tr -s ' ' | cut -d' ' -f2)
  echo "==>" $status
done

echo "Terminating Arctic CLI..."
java -jar build/jars/Arctic.jar -c terminate

echo "Completed playback of ${testgroup}/${testcase} status: ${status}"
```

</details>

<details>
  <summary><strong>Section 7: Troubleshooting Tips & Tricks</strong></summary>

Some useful tips:
1. Debugging can be controlled by passing property "_-Darctic.logLevel=TRACE|DEBUG_" to the java process. Log output will then output to the Java process stdout/err.
2. Make sure recording and playback processes are using the same version of Java, otherwise image encoding may differ
3. Display settings need to match between recording and playback, eg.screen size and OS visual enhancements, for example:
  - On MacOS, disable "True Tone"
4. VNC session "mouse pointer" can cause failures due to mouse artifact in the recording, seems intermittent, just re-record when it happens.
5. On "Linux" intermittent X11 AWT "hangs" are seen during playback when "re-size" window operations are recorded, ie.right-click on resize title bar icon & drag operations. So avoid re-sizing windows on Linux recordings, try and use original window size.

</details>

