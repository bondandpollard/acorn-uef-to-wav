# acorn-uef-to-wav

Convert Unified Emulator Format (UEF) tape images to WAV audio so compatible software can be loaded on the BBC Micro or Acorn Electron using a PC media player instead of a cassette player.

## Copyright and licensing

FreeUEF v0.9 was developed by Thomas Harte in 2004.

Bond & Pollard Ltd does not claim copyright over FreeUEF
or its original documentation.

The original redistribution terms have not been established.
No additional licence is granted for the third-party software.

## Convert UEF to WAV

1. Start FreeUEF on Windows.
2. Select the UEF input file.
3. Check **Output to File** and select a WAV output filename.
4. Click **Play** to generate the WAV file.

Use a separate output location so that generated audio does not replace an original digitised recording. See the [original FreeUEF documentation](Readme.htm).

## Load software onto original hardware

Connect the microcomputer's cassette input to the PC headphone output using the appropriate cassette lead.

For a compatible BASIC program, enter the following on the BBC Micro:

```basic
*TAPE
CHAIN ""
```

For a compatible machine-code program, use `*RUN` instead of `CHAIN ""` as appropriate. On the Acorn Electron, enter `CHAIN ""` for a compatible BASIC program.

On the PC, play the required WAV file at normal speed with a media player. Adjust the playback level if necessary. FreeUEF can also play audio directly when **Output to File** is unchecked.

BBC Micro and Electron software is not always cross-compatible.

## Related resources

- [Acorn Software Recovery and Preservation](https://github.com/bondandpollard/bbc-basic/blob/main/RECOVERY.md) — complete recovery and playback procedure.
- [BBC BASIC archive](https://github.com/bondandpollard/bbc-basic) — original recordings and recovered source.
- [acorn-wav-to-uef](https://github.com/bondandpollard/acorn-wav-to-uef) — working installation of Dominic Ford's Acorn Tape Reader.
- [acorn-wav-to-basic](https://github.com/bondandpollard/acorn-wav-to-basic) — independently developed direct WAV-to-BASIC utility.
