ENE EC Console/DOS/EFI Flash-Update Tool README
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

[Argument list]

  /idx base            use index I/O with I/O base = base, e.g. /idx ff2c
  /idx base (or /edi) /ecsmb bus_no slave_adr
                       use index I/O (or EDI) <--> KBC-SMBus <--> SMBD of 373x.
                       e.g. /idx ff2c /ecsmb 0 c0
  /ftsmb adr           use FTDI-to-SMBD of EC with slave adr, e.g. /ftsmb c0
  /edi                 use FTDI-to-EDI of EC
  (Should specify one of the options above)
  /e                   chip erase. not available for LPC(index I/O), too dangerous.
  /w "bin file"      erase then write bin file
  /v "bin file"      read flash then verify with bin file
  /w "bin file" /v   erase and write bin file then verify
  /d "dump file"     dump flash contents to dump file
  /w0 bin0 start_adr0 end_adr0 /w1 bin1 start_adr1 end_adr1 ... write n files to n regions.
  /v0 bin0 start_adr0 end_adr0 /v1 bin1 start_adr1 end_adr1 ... verify n files with n regions.
  /d0 bin0 start_adr0 end_adr0 /w1 bin1 start_adr1 end_adr1 ... dump n regions to n files.
  /fl "flash list file" optional file with list of SPI flashes.
                       default is FlashRom.def.
  /p0 start_adr0 end_adr0 /p1 start_adr1 end_adr1
                       set at most 2 write-protected blocks, e.g. /p0 1000 3fff
                       write-protected blocks are not written or verified
  /r?                  reset 51 + r0=disable WDT; r1=FF01<--0x02; r2=64<--D8.
  /r3                  64<--8E/9C, 64<--8F.
  /nxr                 don't exit reset mode after done.
  /fix                 will set fixed-code UPM to AAAA in the beginning, FFFF when done.
  /r                   reboot computer when done
  /s                   shutdown computer when done
  /clk KHz             FTDI serial clock, e.g. /clk 400
  /time                show time passed
  /loop [loop_count]   loops for loop_count times. test purpose. press q or ESC to abort.
                       if loop_count not specified, loops forever.
  /showecrw            show EC regs/mem read/write.
  /h                   show this argument list
  /silent              run silently even if errors occur

[Examples]

  1. Assume KB901X uses index I/O base 0x380, bin file 901x.bin, verify enabled,
     reset mode2(see below), protect 0~0xfff area:

     EcFlash /idx 380 /w 901x.bin /v /p0 0 fff /r2

  2. Assume IO373X is connected to KB901X above with SMBUS 0, addr C0, bin file 373x.bin,
     verify enabled, reset mode3(see below):

     EcFlash /idx 380 /ecsmb 0 c0 /w 373x.bin /v /r3

  3. KB39XX is similar to 901X; In addition, you can specify a SPI-flash-model-list INI file:

     EcFlash /idx 380 /w 39xx.bin /v /r2 /fl flash_list.ini

     If /fl not specified, a built-in flash-model-list is used.

[Reset Modes]

  /r? programs the EC or handshakes with EC firmware, so the tool can safely update flash.
  Note: If there are 2 ECs (slate-EC + dock-EC), when updating dock-EC, reset mode is performed
        on slate-EC.

       Before flash-update                               After flash-update
  -----------------------------------------------------------------------------------------------
  /r0: Disable WDT, Stop 8051.                           Run 8051.
  /r1: Write FF01 0x02, Wait FF01 0x82, Stop 8051.       Run 8051.
  /r2: Write Port64 0xD8, Wait F710 2, Stop 8051.        Run 8051, Wait F710 0, Write Port66 0x8C.
  /r3: Write Port64 0x8E, Write Port64 0x9C,             Write Port64 0x8F.
       Delay 1200ms, WDT_LED/LEDCFG for 373X.
