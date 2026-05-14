# Android Root Detection Bypass Lab using Frida & Objection

## Overview

This lab demonstrates how to:

* Install and configure Objection.
* Start and validate Frida communication with an Android emulator.
* Connect to an Android application using Objection.
* Attempt to bypass root detection.
* Analyze Java and native root detection mechanisms.
* Use `frida-trace` to inspect native function calls.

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

![Step 1](images/1.png)

---

# Step 2 — Verifying Frida Communication

The communication between the host machine and the Android emulator was verified using `frida-ps -Uai`.

This command lists all applications running on the connected Android device.

Command used:

```bash
frida-ps -Uai
```

## Screenshot

![Step 2](images/2.png)

---

# Step 3 — Detecting the Target Application

The target application `Uncrackable1` was launched on the emulator.

Using `frida-ps -Uai`, the application process and package identifier were identified.

Target package:

```text
owasp.mstg.uncrackable1
```

## Screenshot

![Step 3](images/3.png)

---

# Step 4 — Launching Objection and Applying Root Bypass

Objection was attached to the target application.

The command `android root disable` was executed to install Frida hooks intended to bypass Java-based root detection.

Commands used:

```bash
objection -n owasp.mstg.uncrackable1 start
android root disable
```

## Screenshot

![Step 4](images/4.png)

---

# Step 5 — Root Detection Before Bypass

Before the bypass was fully applied, the application detected root access and displayed a security warning.

The application then terminated itself.

## Screenshot

![Step 5](images/5.png)

---

# Step 6 — Attempting Spawn Injection with Objection

A spawn-based injection was attempted using Objection startup commands.

The objective was to inject hooks before the application executed its root checks.

Command used:

```bash
objection -n owasp.mstg.uncrackable1 --spawn start --startup-command "android root disable"
```

## Screenshot

![Step 6](images/6.png)

---

# Step 7 — Application State After Hook Injection

After using spawn injection, the application launched without immediately showing the root detection popup.

This indicates that the bypass partially affected the application's behavior.

## Screenshot

![Step 7](images/7.png)

---

# Step 8 — Verifying the Running Application Process

The process status of the target application was verified using `frida-ps`.

Command used:

```bash
frida-ps -Uai | grep -i uncrackable
```

## Screenshot

![Step 8](images/8.png)

---

# Step 9 — Automating Multiple Startup Commands

Multiple startup commands were chained together using Objection.

This demonstrates how several actions can be executed automatically when attaching to the application.

Command used:

```bash
objection -n owasp.mstg.uncrackable1 --spawn start \
  --startup-command "android root disable" \
  --startup-command "android hooking search classes root"
```

The application still terminated after startup, showing the limitations of Java-only hooks against some protections.

## Screenshot

![Step 9](images/9.png)

---

# Step 10 — Native Function Tracing with Frida-Trace

`frida-trace` was used to monitor native libc functions commonly involved in root detection.

Intercepted functions:

* open
* access
* stat
* openat

Command used:

```bash
frida-trace -U -i open -i access -i stat -i openat -N owasp.mstg.uncrackable1
```

The generated handlers confirm that Frida successfully attached to native function calls.

## Screenshot

![Step 10](images/10.png)

---

# Conclusion

This lab demonstrated how Frida and Objection can be used to analyze and bypass Android root detection mechanisms.

Key points learned:

* Installing and configuring Objection.
* Running Frida server on Android.
* Attaching dynamically to Android applications.
* Applying Java-based root bypass hooks.
* Understanding the limitations of Java-only hooks.
* Exploring native root detection using `frida-trace`.

The lab also highlighted that some applications implement stronger native protections that require deeper Frida instrumentation beyond standard Objection modules.
