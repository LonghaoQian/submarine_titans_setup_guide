# Submarine Titans Setup Guide

This repository contains a Windows 11 setup guide for the Steam version of **Submarine Titans**, including instructions for applying the official v1.1 patch and the unofficial **SubTitans compatibility patch**.

## What is included

- `doc/Submarine_Titans_Windows11_Setup_Guide.docx`: Detailed installation and troubleshooting steps.
- `official_1.1_patch/`: Official Submarine Titans 1.1 patch assets.
- `SubTitans_unofficial_patch/`: Compatibility patch files for modern Windows.

## Summary

The guide covers the complete working setup on Windows 11 using the Steam release. It explains how to:

- install or verify the Steam version of Submarine Titans
- run `STConfig.exe` as administrator to fix registry settings
- enable DirectPlay when Windows prompts for it
- apply a registry fix needed before installing the official v1.1 patch
- install the official v1.1 patch successfully
- copy the SubTitans patch files (`d3drm.dll`, `subtitans.dll`, `subtitans.ini`)
- configure `STConfig.exe` and apply compatibility settings for `ST.exe`

## Notes

The procedure is designed to avoid the common errors caused by having the wrong game version or missing DirectPlay support. If the game still fails to start, the guide also includes troubleshooting steps for registry errors, player name issues, and internal patch compatibility errors.

## How to use this repo

1. Open `doc/Submarine_Titans_Windows11_Setup_Guide.docx` for the full step-by-step installation and troubleshooting instructions.
2. Use the `official_1.1_patch/` folder to store or reference the official Submarine Titans 1.1 patch assets.
3. Use the `SubTitans_unofficial_patch/` folder for the SubTitans compatibility patch files you need to copy into the game folder.
4. Follow the guide in the document and verify:
   - `STConfig.exe` is run as administrator
   - DirectPlay is enabled when prompted
   - the official patch is installed before copying SubTitans files
   - `ST.exe` compatibility settings are applied if needed

If you prefer a plain text summary, the top of this README provides the key setup steps at a glance.
