# HexHound

### A Division of ZephyrSec Internet Security

## Overview

HexHound is a modern reverse engineering, malware analysis, and software investigation workbench designed for cybersecurity researchers, malware analysts, game security teams, and software engineers.

Inspired by tools such as Ghidra, IDA Pro, dnSpy, ILSpy, and modern malware analysis platforms, HexHound focuses on understanding how software operates, identifying malicious behavior, and mapping relationships between binaries, libraries, and runtime components.

Unlike traditional reverse engineering tools that focus solely on disassembly, HexHound aims to provide a unified analysis environment capable of understanding modern software ecosystems, including .NET applications, Unity games, native binaries, plugins, and dynamically loaded modules.

---

# Core Purpose

HexHound helps analysts answer questions such as:

* What does this executable actually do?
* What DLLs does this application depend on?
* Which functions reference a specific API?
* Is this Unity game loading malicious code?
* How are managed and native components interacting?
* What network activity is this software capable of?
* What code paths are reachable from a suspicious function?

---

# Key Features

## Native Binary Analysis

HexHound provides analysis for:

* Windows PE executables
* DLL files
* ELF binaries
* Shared libraries
* Drivers
* Packed executables

Capabilities include:

* Disassembly
* Function analysis
* String extraction
* Symbol reconstruction
* Import/export analysis
* Control flow visualization
* Cross-reference navigation

---

## Advanced .NET Analysis

Modern malware increasingly targets the .NET ecosystem.

HexHound includes dedicated support for:

* .NET Framework
* .NET Core
* .NET 5+
* C#
* VB.NET
* F#

Features include:

* High-quality decompilation
* Assembly inspection
* Metadata exploration
* Method references
* Namespace mapping
* Type hierarchy analysis
* Dependency visualization

---

## Dependency Intelligence

One of HexHound's defining features is dependency awareness.

The platform automatically maps relationships between:

* Executables
* DLLs
* Managed assemblies
* Plugins
* Runtime-loaded modules

Analysts can instantly see:

* What references a function
* What references a DLL
* Which assemblies interact
* Runtime loading chains
* Reflection-based usage
* Dependency graphs

This makes large applications significantly easier to understand.

---

## Unity Security Analysis

Unity has become one of the most targeted game engines for malware distribution, cheat loaders, credential stealers, and malicious modifications.

HexHound contains dedicated Unity analysis tools capable of understanding:

* Assembly-CSharp.dll
* UnityPlayer.dll
* IL2CPP applications
* Asset bundles
* Managed plugins
* BepInEx modifications
* MelonLoader modifications

Features include:

* Unity project structure recognition
* Game-specific dependency mapping
* Cheat detection
* Mod inspection
* Loader analysis
* Network behavior identification
* Suspicious code detection

---

## Malware Analysis

HexHound assists analysts in investigating:

* Trojans
* Credential stealers
* RATs
* Loaders
* Injectors
* Cryptocurrency miners
* Game-targeted malware

Analysis capabilities include:

* Static analysis
* Behavioral indicators
* API usage detection
* Network endpoint extraction
* Persistence mechanism detection
* Obfuscation identification

---

## Cross-Reference Engine

The HexHound Reference Engine allows investigators to follow relationships throughout an application.

Examples include:

* Function → Function
* Function → DLL
* DLL → DLL
* Class → Class
* Assembly → Assembly
* Native → Managed
* Managed → Native

This creates a navigable software intelligence graph that helps analysts understand complex software far faster than traditional tools.

---

# Target Users

HexHound is built for:

* Reverse Engineers
* Malware Analysts
* Threat Researchers
* Game Security Teams
* Anti-Cheat Developers
* Incident Responders
* Software Security Engineers

---

# Vision

HexHound's goal is to become the modern reverse engineering platform for the Unity and .NET era, combining traditional binary analysis with deep dependency intelligence and malware-focused workflows.

Rather than simply showing assembly instructions, HexHound helps analysts understand how an entire application ecosystem behaves.

---

# Relationship to ZephyrSec

HexHound is developed and maintained by ZephyrSec Internet Security as a specialized software analysis and malware investigation platform.

While ZephyrSec focuses on cybersecurity services and research, HexHound serves as the dedicated reverse engineering and malware analysis toolset powering those investigations.
