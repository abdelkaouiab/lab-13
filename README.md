# Android Root Detection Bypass using Frida & Objection

## Objective

The goal of this lab was to:

* Install and configure Frida and Objection.
* Connect to an Android emulator using ADB.
* Analyze a protected Android application.
* Bypass Android root detection mechanisms.
* Use Frida tools to inspect native function calls.

Target application:

```text
OWASP MSTG UnCrackable Level 1
```

---

# Step 1 — Installing Objection

In this step, Objection was installed using `pipx` and verified successfully.

Commands used:

```bash
pipx install objection
objection version
objection --help
```

## Screenshot

![Step 1](images/1\(18\).png)

---

# Step 2 — Verifying Frida Communication

The communication between the host machine and the Android emulator was verified using `frida-ps -Uai`.

This command lists all applications running on the connected Android device.

## Screenshot

![Step 2](images/2\(19\).png)

---

# Step 3 — Detecting the Target Application

The target application `UnCrackable1` was launched on the emulator.

The process was successfully detected using Frida.

Command used:

```bash
frida-ps -Uai
```

## Screenshot

![Step 3](images/3\(18\).png)

---

# Step 4 — Starting Objection Session

An Objection interactive session was started on the target application.

The `android root disable` command was executed to install root bypass hooks dynamically.

Commands used:

```bash
objection -n owasp.mstg.uncrackable1 start
android root disable
```

## Screenshot

![Step 4](images/4\(9\).png)

---

# Step 5 — Root Detection Triggered

Before bypassing the protection correctly, the application detected the rooted environment and displayed a security alert.

The application terminated automatically after detecting root access.

## Screenshot

![Step 5](images/5\(6\).png)

---

# Step 6 — Attempting Spawn Injection

An attempt was made to inject hooks automatically during application startup using `--spawn`.

Commands used:

```bash
objection -n owasp.mstg.uncrackable1 --spawn start \
--startup-command "android root disable"
```

During this step, the session detached unexpectedly and generated an error.

## Screenshot

![Step 6](images/6\(5\).png)

---

# Step 7 — Application State After Injection

After the hook injection attempt, the application opened without immediately displaying the root detection popup.

This behavior indicated that the instrumentation partially affected the application lifecycle.

## Screenshot

![Step 7](images/7\(5\).png)

---

# Step 8 — Verifying Running Processes

The process list was checked again to verify whether the target application was still active.

Command used:

```bash
frida-ps -Uai | grep -i uncrackable
```

## Screenshot

![Step 8](images/8\(2\).png)

---

# Step 9 — Multiple Startup Commands

A new attempt was made to execute multiple startup commands automatically with Objection.

Commands used:

```bash
objection -n owasp.mstg.uncrackable1 --spawn start \
--startup-command "android root disable" \
--startup-command "android hooking search classes root"
```

The application crashed again during startup.

## Screenshot

![Step 9](images/9\(2\).png)

---

# Step 10 — Native Function Tracing with Frida

Finally, `frida-trace` was used to monitor native libc functions such as:

* open
* access
* stat
* openat

This step helps analyze native root detection techniques implemented in C/C++.

Command used:

```bash
frida-trace -U -i open -i access -i stat -i openat -N owasp.mstg.uncrackable1
```

## Screenshot

![Step 10](images/10\(8\).png)

---

# Conclusion

During this lab, several Android dynamic instrumentation techniques were explored using Frida and Objection.

The lab demonstrated:

* Installation and configuration of Objection.
* Interaction with Android applications through Frida.
* Root detection bypass attempts.
* Hook injection techniques.
* Native function tracing using `frida-trace`.

The experiment also highlighted that some Android applications implement advanced protections that may terminate the process when instrumentation is detected.

This lab provided practical experience in Android mobile application security analysis and runtime instrumen
