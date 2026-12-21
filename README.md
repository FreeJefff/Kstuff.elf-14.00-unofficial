# Kstuff – PS5 FW 14.00 (Unofficial Custom Build)

This is an unofficial custom build of **kstuff NG**, based on the original source code:

**Original repository:** https://github.com/mja00/kstuff-ng/tree/feat/14.00-no-tf

I used the original source code and compiled it into an `.elf` payload for PS5 injection.

The compilation and ELF packaging were done by me. The original code and development belong to their respective authors and contributors.

## Credits
- Original kstuff-unofficial NG project: [mja00/kstuff-ng](https://github.com/mja00/kstuff-ng)
- Kstuff is the result of the work and contributions of the original developers: sleirsgoevy, EchoStretch, AsakuraFuuko, drakmor, ArkSama, zecoxao, flatz, idlesauce, buzzer-re, Al-Azif and Pharaoh2k.

All credit for kstaff and its development belongs to them. I only compiled the source code( from 
mja00)  into this custom ELF build.

Special thanks to everyone else who contributed to the project. Apologies to anyone I haven't mentioned or tagged!

## Installation / Usage

1. Run a compatible PS5 exploit to enable Debug Settings and start the ELF loader.
2. Make sure the loader is listening on TCP port **9021**.
3. Use a payload injector to send the `kstuff.elf` file to the PS5 through port **9021**.

## Build Information
- **Build:** Custom compilation
- **Target firmware:** PS5 14.00 (tested with 2 games) (14.10 not tested)
- **Format:** ELF

This is an unofficial custom build, not an official release or a project developed by me from scratch. Compatibility with other firmware versions is not guaranteed.

Use at your own risk.
