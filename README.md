# Obscure Systems Games DB for MiSTer - Sony PocketStation

**Public testing release.** Game files are hosted in the OSGDB Internet Archive item and installed through MiSTer Downloader.

76 standalone game and minigame files selected from the TOSEC preservation collections and additional sources. All candidate files were loaded into the open-source [Pokket emulator](https://github.com/mentalfoundry/Pokket) using the same replacement BIOS as the installed September 2026 [MiSTer core](https://github.com/MiSTer-devel/PocketStation_MiSTer). The tests ran with no PlayStation or infrared peer connected and captured LCD changes under directional and action input. These are short functional checks, and MiSTer gameplay and longer sessions still need testing. Utilities, link-dependent software, questionable duplicates, unsupported SN developer files and save-only files are documented in the local review. The GME and BIN candidate files retain their original bytes.

### Installation

```ini
[ajgowans/osgdb-pocketstation]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-pocketstation/db/db.json.zip
```
