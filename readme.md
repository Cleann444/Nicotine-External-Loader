Nicotine External Loader
<p align="center"> <img src="https://img.shields.io/badge/platform-Windows-0ea5e9?style=for-the-badge&logo=windows&logoColor=white" alt="Platform"> <img src="https://img.shields.io/badge/type-External-8b5cf6?style=for-the-badge" alt="Type"> <img src="https://img.shields.io/badge/status-active-22c55e?style=for-the-badge" alt="Status"> <img src="https://img.shields.io/badge/license-MIT-64748b?style=for-the-badge" alt="License"> </p><p align="center"> <b>A standalone external loader for Roblox.</b><br> <sub>Runs alongside the client. No injection. No DLL.</sub> </p><p align="center"> <a href="https://github.com/Cleann444/Nicotine-External-Loader/releases/download/v1/NicotineExternal.zip"> <img src="https://img.shields.io/badge/⬇_Download-NicotineExternal.exe-22c55e?style=for-the-badge&logo=windows&logoColor=white" alt="Download NicotineExternal.exe"> </a> </p>
What is this?
Nicotine is an external loader for Roblox — meaning it operates entirely outside of the game process from a separate executable.

It's not an injected module, it doesn't hook into the client, and it doesn't modify any game files. It's a standalone binary that runs on your machine and interfaces with the client from the outside.

This repository exists to distribute and document the loader itself — not a feature list.

Why external?
Injected	External
DLL inside the process	Separate process
Touches game memory directly	Interfaces from outside
High detection surface	Minimal footprint
Fragile across updates	Independent
The goal is a loader that stays out of the way and keeps the client untouched.

Requirements
Windows 10 / 11 (64-bit)

.NET Runtime (if applicable — edit this)

Roblox client installed
