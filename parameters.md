# List of Parameters to use in the system.xml

### Amstrad CPC GX4000

**Emulator Name:** MAME<br>
**Emulator Location:** [MAME Folder]\mame.exe<br>
**Extract File Before Launch:** false<br>
**Emulator Parameters:** gx4000 -cart<br>

### Atari 2600

**Emulator Name:** Retroarch<br>
**Emulator Location:** [Retroarch Folder]\retroarch.exe<br>
**Extract File Before Launch:** false<br>
**Emulator Parameters:** -L "[Retroarch Folder]\cores\stella_libretro.dll" -c "[Retroarch Folder]\Config.cfg" -f<br>
**Emulator Parameters Example:** -L "D:\Emulators\Retroarch\cores\stella_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f<br>

### Atari 5200

**Emulator Name:** Altirra<br>
**Emulator Location:** [Altirra Folder]\Altirra64.exe<br>
**Extract File Before Launch:** false<br>
**Emulator Parameters:** <br>

### Atari 7800

**Emulator Name:** Retroarch<br>
**Emulator Location:** [Retroarch Folder]\retroarch.exe<br>
**Extract File Before Launch:** false<br>
**Emulator Parameters:** -L "[Retroarch Folder]\cores\prosystem_libretro.dll" -c "[Retroarch Folder]\Config.cfg" -f<br>
**Emulator Parameters Example:** -L "D:\Emulators\Retroarch\cores\prosystem_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f<br>

### Atari 8-Bit

**Emulator Name:** Altirra<br>
**Emulator Location:** [Altirra Folder]\Altirra64.exe<br>
**Extract File Before Launch:** false<br>
**Emulator Parameters:** <br>

### Atari Jaguar

**Emulator Name:** BigPEmu<br>
**Emulator Location:** [BigPEmu Folder]\BigPEmu.exe<br>
**Extract File Before Launch:** false<br>
**Emulator Parameters:** <br>

### Atari Jaguar CD

**Emulator Name:** BigPEmu<br>
**Emulator Location:** [BigPEmu Folder]\BigPEmu.exe<br>
**Format To Search In System Folder:** zip, cdi<br>
**Extract File Before Launch:** true<br>
**Format To Launch After Extraction:** cue, cdi<br>
**Emulator Parameters:** <br>

### Atari Lynx

**Emulator Name:** Retroarch<br>
**Emulator Location:** [Retroarch Folder]\retroarch.exe<br>
**Extract File Before Launch:** false<br>
**Emulator Parameters:** -L "[Retroarch Folder]\cores\mednafen_lynx_libretro.dll" -c "[Retroarch Folder]\Config.cfg" -f<br>
**Emulator Parameters Example:** -L "D:\Emulators\Retroarch\cores\mednafen_lynx_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f<br>

### Atari ST

**Emulator Name:** Retroarch<br>
**Emulator Location:** [Retroarch Folder]\retroarch.exe<br>
**Emulator Parameters:** -L "[Retroarch Folder]\cores\hatari_libretro.dll" -c "[Retroarch Folder]\Config.cfg" -f<br>
**Emulator Parameters Example:** -L "D:\Emulators\Retroarch\cores\hatari_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f<br><br>

**Emulator Name:** Hatari<br>
**Emulator Location:** [Hatari Folder]\hatari.exe<br>
**Emulator Parameters:** <br>


  <SystemConfig>
    <SystemName>Atari 7800</SystemName>
    <SystemFolder>G:\Atari 7800</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\prosystem_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Atari 8-Bit</SystemName>
    <SystemFolder>G:\Atari 8-Bit</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Altirra</EmulatorName>
        <EmulatorLocation>D:\Emulators\Altirra\Altirra64.exe</EmulatorLocation>
        <EmulatorParameters></EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Atari Jaguar</SystemName>
    <SystemFolder>G:\Atari Jaguar</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>BigPEmu</EmulatorName>
        <EmulatorLocation>D:\Emulators\BigPEmu\BigPEmu.exe</EmulatorLocation>
        <EmulatorParameters></EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Atari Jaguar CD</SystemName>
    <SystemFolder>G:\Atari Jaguar CD</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
      <FormatToSearch>cdi</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>true</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch>cue</FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>BigPEmu</EmulatorName>
        <EmulatorLocation>D:\Emulators\BigPEmu\BigPEmu.exe</EmulatorLocation>
        <EmulatorParameters></EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Atari Lynx</SystemName>
    <SystemFolder>G:\Atari Lynx</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mednafen_lynx_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Atari ST</SystemName>
    <SystemFolder>G:\Atari ST</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch>st</FormatToLaunch>
      <FormatToLaunch>msa</FormatToLaunch>
      <FormatToLaunch>stx</FormatToLaunch>
      <FormatToLaunch>dim</FormatToLaunch>
      <FormatToLaunch>ipf</FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\hatari_libretro.dll" -c "D:\Emulators\Retroarch\hatari.cfg" -f</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Hatari</EmulatorName>
        <EmulatorLocation>D:\Emulators\Hatari\hatari.exe</EmulatorLocation>
        <EmulatorParameters></EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Bandai WonderSwan</SystemName>
    <SystemFolder>G:\Bandai WonderSwan</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mednafen_wswan_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Bandai WonderSwan Color</SystemName>
    <SystemFolder>G:\Bandai WonderSwan Color</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mednafen_wswan_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Casio PV-1000</SystemName>
    <SystemFolder>G:\Casio PV-1000</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME pv1000</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>pv1000 -cart</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>ColecoVision</SystemName>
    <SystemFolder>G:\ColecoVision</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\gearcoleco_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Commodore 64</SystemName>
    <SystemFolder>G:\Commodore 64</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\vice_x64_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Commodore Amiga CD32</SystemName>
    <SystemFolder>G:\Commodore Amiga CD32</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>chd</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\puae_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Magnavox Odyssey 2</SystemName>
    <SystemFolder>G:\Magnavox Odyssey 2</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\o2em_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME</SystemName>
    <SystemFolder>G:\MAME\MAME Roms</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME\MAME Roms"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Atari</SystemName>
    <SystemFolder>G:\MAME Atari</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Atari"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Bally Midway</SystemName>
    <SystemFolder>G:\MAME Bally Midway</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Bally Midway"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Banpresto</SystemName>
    <SystemFolder>G:\MAME Banpresto</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Banpresto"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Capcom</SystemName>
    <SystemFolder>G:\MAME Capcom</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Capcom"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Data East</SystemName>
    <SystemFolder>G:\MAME Data East</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Data East"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Irem</SystemName>
    <SystemFolder>G:\MAME Irem</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Irem"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Jaleco</SystemName>
    <SystemFolder>G:\MAME Jaleco</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Jaleco"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Konami</SystemName>
    <SystemFolder>G:\MAME Konami</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Konami"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Midway</SystemName>
    <SystemFolder>G:\MAME Midway</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Midway"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Mitchell</SystemName>
    <SystemFolder>G:\MAME Mitchell</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Mitchell"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Namco</SystemName>
    <SystemFolder>G:\MAME Namco</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Namco"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Nintendo</SystemName>
    <SystemFolder>G:\MAME Nintendo</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Nintendo"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Sammy</SystemName>
    <SystemFolder>G:\MAME Sammy</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Sammy"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Sega</SystemName>
    <SystemFolder>G:\MAME Sega</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Sega"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME SNK</SystemName>
    <SystemFolder>G:\MAME SNK</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME SNK"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Sony ZiNc</SystemName>
    <SystemFolder>G:\MAME Sony ZiNc</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Sony ZiNc"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Taito</SystemName>
    <SystemFolder>G:\MAME Taito</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Taito"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Tecmo</SystemName>
    <SystemFolder>G:\MAME Tecmo</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Tecmo"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>MAME Visco</SystemName>
    <SystemFolder>G:\MAME Visco</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>MAME</EmulatorName>
        <EmulatorLocation>D:\Emulators\MAME\mame.exe</EmulatorLocation>
        <EmulatorParameters>-rompath "G:\MAME Visco"</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mame_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Mattel Aquarius</SystemName>
    <SystemFolder>G:\Mattel Aquarius MAME Roms</SystemFolder>
    <SystemIsMAME>true</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch>rom</FormatToLaunch>
      <FormatToLaunch>bin</FormatToLaunch>
      <FormatToLaunch>sna</FormatToLaunch>
      <FormatToLaunch>caq</FormatToLaunch>
      <FormatToLaunch>bas</FormatToLaunch>
      <FormatToLaunch>wav</FormatToLaunch>
      <FormatToLaunch>ram</FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>AquaLite</EmulatorName>
        <EmulatorLocation>D:\Emulators\AquaLite\AquaLite.exe</EmulatorLocation>
        <EmulatorParameters></EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Mattel Intellivision</SystemName>
    <SystemFolder>G:\Mattel Intellivision</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>true</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch>int</FormatToLaunch>
      <FormatToLaunch>rom</FormatToLaunch>
      <FormatToLaunch>bin</FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\freeintv_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Microsoft MSX</SystemName>
    <SystemFolder>G:\Microsoft MSX</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>true</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch>rom</FormatToLaunch>
      <FormatToLaunch>mx1</FormatToLaunch>
      <FormatToLaunch>mx2</FormatToLaunch>
      <FormatToLaunch>dsk</FormatToLaunch>
      <FormatToLaunch>cas</FormatToLaunch>
      <FormatToLaunch>ri</FormatToLaunch>
      <FormatToLaunch>col</FormatToLaunch>
      <FormatToLaunch>sg</FormatToLaunch>
      <FormatToLaunch>sc</FormatToLaunch>
      <FormatToLaunch>m3u</FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch fmsx</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\fmsx_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch bluemsx</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\bluemsx_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Microsoft MSX2</SystemName>
    <SystemFolder>G:\Microsoft MSX2</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>true</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch>rom</FormatToLaunch>
      <FormatToLaunch>mx1</FormatToLaunch>
      <FormatToLaunch>mx2</FormatToLaunch>
      <FormatToLaunch>dsk</FormatToLaunch>
      <FormatToLaunch>cas</FormatToLaunch>
      <FormatToLaunch>ri</FormatToLaunch>
      <FormatToLaunch>col</FormatToLaunch>
      <FormatToLaunch>sg</FormatToLaunch>
      <FormatToLaunch>sc</FormatToLaunch>
      <FormatToLaunch>m3u</FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch fmsx</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\fmsx_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch bluemsx</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\bluemsx_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Microsoft Windows</SystemName>
    <SystemFolder>G:\Microsoft Windows</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>lnk</FormatToSearch>
      <FormatToSearch>bat</FormatToSearch>
      <FormatToSearch>exe</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Direct Launch</EmulatorName>
        <EmulatorLocation></EmulatorLocation>
        <EmulatorParameters></EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Microsoft Xbox</SystemName>
    <SystemFolder>I:\Microsoft Xbox Roms</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>iso</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Xemu</EmulatorName>
        <EmulatorLocation>D:\Emulators\Xemu\xemu.exe</EmulatorLocation>
        <EmulatorParameters>-full-screen -dvd_path</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Microsoft Xbox 360</SystemName>
    <SystemFolder>I:\Microsoft Xbox360 Roms</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>iso</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Xenia</EmulatorName>
        <EmulatorLocation>D:\Emulators\Xenia\xenia.exe</EmulatorLocation>
        <EmulatorParameters></EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>NEC PC Engine</SystemName>
    <SystemFolder>G:\NEC PC Engine</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mednafen_pce_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>NEC PC Engine CD</SystemName>
    <SystemFolder>G:\NEC PC Engine CD</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>chd</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mednafen_pce_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>NEC PC-FX</SystemName>
    <SystemFolder>G:\NEC PC-FX</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>chd</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mednafen_pcfx_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>NEC SuperGrafx</SystemName>
    <SystemFolder>G:\NEC SuperGrafx</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mednafen_supergrafx_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Nintendo 3DS</SystemName>
    <SystemFolder>I:\Nintendo 3DS</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>3ds</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\RetroArch\cores\citra_libretro.dll" -c "D:\Emulators\RetroArch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Citra</EmulatorName>
        <EmulatorLocation>D:\Emulators\Citra\Citra\nightly\citra-qt.exe</EmulatorLocation>
        <EmulatorParameters></EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Nintendo 64</SystemName>
    <SystemFolder>G:\Nintendo 64</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mupen64plus_next_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Nintendo 64DD</SystemName>
    <SystemFolder>G:\Nintendo 64DD</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>false</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch></FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\Retroarch\cores\mupen64plus_next_libretro.dll" -c "D:\Emulators\Retroarch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
  <SystemConfig>
    <SystemName>Nintendo DS</SystemName>
    <SystemFolder>G:\Nintendo DS</SystemFolder>
    <SystemIsMAME>false</SystemIsMAME>
    <FileFormatsToSearch>
      <FormatToSearch>zip</FormatToSearch>
    </FileFormatsToSearch>
    <ExtractFileBeforeLaunch>true</ExtractFileBeforeLaunch>
    <FileFormatsToLaunch>
      <FormatToLaunch>nds</FormatToLaunch>
      <FormatToLaunch>bin</FormatToLaunch>
    </FileFormatsToLaunch>
    <Emulators>
      <Emulator>
        <EmulatorName>Retroarch melonds</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\RetroArch\cores\melonds_libretro.dll" -c "D:\Emulators\RetroArch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
      <Emulator>
        <EmulatorName>Retroarch desmume</EmulatorName>
        <EmulatorLocation>D:\Emulators\RetroArch\retroarch.exe</EmulatorLocation>
        <EmulatorParameters>-L "D:\Emulators\RetroArch\cores\desmume_libretro.dll" -c "D:\Emulators\RetroArch\Config.cfg" -f</EmulatorParameters>
      </Emulator>
    </Emulators>
  </SystemConfig>
