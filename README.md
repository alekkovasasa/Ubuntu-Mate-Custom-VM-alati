--------------------------------------------------------------------------------
1. Verzija 1.2.2 je za Ubuntu Mate 26.04.
2. Verzija 1.2.12 je za Ubuntu Mate 26.10.
3. Verzija 1.2.13 dodata podrška za zvuk u qemu.
4. Verzija 1.2.14 računa širinu slike u odnosu na font i tabove.
5. Verzija 1.3.0 dodata podrška za engleski jezik.
--------------------------------------------------------------------------------
Ubuntu Mate Custom VM alati - jedan grafički program za:

1. BleachBit - Čisti vaš nalog ili sistemske fajlove.
2. Create live ISO - Pravi custom Live ISO (skripta je ugrađena u ovaj fajl).
3. Create VM files - qcow2 disk + OVMF_VARS (+ TPM) za Linux, MacOSX ili Windows.
4. Start QEMU - Pokreće ISO ili instalirani OS u QEMU-u.
5. Write Linux ISO - Upisuje Linux ISO na USB.
6. Write MacOsX DMG - Upisuje MacOSX DMG na USB.
7. Write Windows ISO - Upisuje Windows ISO USB.
8. Info - Informacije o programu.
9. Disclaimer - odricanje od odgovornosti (MacOSX i Windows samo za testiranje).
   Verzija programa 1.2.2 je prilagođena za Ubuntu Mate 26.04,
   a verzija programa 1.2.12 je prilagođena za Ubuntu Mate 26.10.
--------------------------------------------------------------------------------
 Uputstvo za particionisanje diskova (UEFI i LEGACY):
1. Za UEFI sistem obavezna je GPT šema tabele particija.
    - Tabela particija: GPT
    - Particije:-/boot/efi, 512 MB, FAT32.
                -/ root, 20–30 GB, ext4.
2.Legacy sistem koristi MBR šemu tabele particija.
    - Tabela particija: MBR ili GPT (MBR je standard).
    - Particije:-/ root, i /home), ext4.
Opis: MBR zapis je na početku diska (sektor 0) čuva prvu fazu GRUB-a,
            dok se ostali fajl sistemi smeštaju direktno u root particiju.
Šta je sa /boot i /boot/grub particijama?
   - /boot particija: Danas se retko koristi, osim ako enkriptujete ceo disk,
     obično je veličine 1 GB (ext4).
   - /boot/grub particija: Nije potrebna ni UEFI ni Legacy režimu.
   - GRUB konfiguracija i moduli se automatski smeštaju unutar glavne / (root)
     particije (u /boot/grub) ili unutar /boot/efi (u UEFI modu).
--------------------------------------------------------------------------------
 Uputstvo za instalaciju Ubuntu Mate Custom LIVE.
 1. Instalirati program Ventoy u linux.
 2. Ventoy instalirati na USB memoriju.
 3. Na USB memoriju kopirati jedan ili više *.iso fajlova.
 4. Restartovati računar.
 5. Pokrenuti ga sa USB (F8, F9, F12 ...)
 6. Izabrati LIVE po želji.
 7. U zavisnosti od podešavanja BIOS-a (Legacy ili UEFI),
    LIVE će se tako i podići.
 8. Sa Desktopa pokrenuti Install Ubuntu (26.04 ili 22.04).
 9. Welcome note -> Next
10. Europe Belgrade -> Next
11. English(US) Default -> Next
12. Izabrati Erase disk: free space 1MiB, vda1 512MB Fat32,
                         vda2 19,53GiB  ext4 /,
                         vda3 else 100% ext4 /home -> Next
11. Your Full Name (ime)
12. login          (ime)
13. Computer Name  (ime)
14. Password
15. Repeat Password
16. Log in automaticaly...
17. Use the same password...  -> Next
18. Install
20. Instalacija GRUB-a UEFI OK
21. Instalacija GRUB-a /dev/vda1(sda1) 512Mib vfat(Fat32)
22. Instalacija GRUB-a Root particija /dev/vda2 (ext4) YES
23. Restart computer Done
24. Napomena:
    - Folder /home/user/Desktop/share je šerovan folder.
    - Windows + E -> otvara Caja file manager.
    - Ctrl + Shift + T -> prevodi selektovani tekst.
    - Ctrl + Alt + Esc -> sa X ubija zaglavljen prozor.
    - Ctrl + Alt + Backspace -> na silu se odloguje.
    - Ctrl + Alt + Delete -> na silu ide u restart.
    - Firefox Downloads /home/user/Desktop.
    - Googl Chrome /home/user/Downloads promeniti u /home/user/Desktop. 
----------------------------------------------------------------------------------
 Uputstvo za instalaciju Ubuntu SERVER Custom LIVE.
 1. Server instaler sada pravi particije po zadatom opisu.
 2. Prvo se bira disk i prikaže veličina diska i koliko ima slobodnog prostora.
 3. Za svaku particiju (3, 4, 5…) bira se:
    namena:         /, /home, /var, /srv, /opt, /boot, swap
                    ili neki drugi mount point koji upišeš;
    fajl sistem:    ext4, xfs ili btrfs (za swap se ovo preskače);
    veličina:       upisuješ 512M, 20G, 1T, ili procenat preostalog dela, npr. 50%.
                    Unos 100% uzima sav preostali prostor i tada je podela gotova.
 4. Pri svakom koraku vidi se šta je već definisano i koliko je još slobodno.
 5. Posle svake particije vas pita da li dodajete još jednu.
 6. Ako odgovoriš “No”, ostatak diska ostaje neraspodeljen.
 7. Rezime: pre početka instalacije prikazuje celu tabelu particija.

 - Particije 1 (bios_grub, 1 MiB) i 2 (EFI, 512 MiB) se uvek prave automatski.
 - Bez njih ne radi dizanje na UEFI i Legacy.
 - Tvoje particije počinju od broja 3.
 - Root (/) je obavezan i mora imati bar 4 GiB.
 - Ako pokušaš da sa swap ili nekom drugom particijom pojedeš sav prostor za root,
   skripta to odbije i traži novi unos.
 - Fstab, formatiranje i redosled montiranja prate tvoj plan.
 - Razdvojeni /home ili /var dobiju sadržaj iz live sistema.
 - Dodati su paketi xfsprogs i btrfs-progs u server ISO, da bi XFS i Btrfs radili.
--------------------------------------------------------------------------------
 - Instalacija servera se ručno pokreće komandom "sudo server-install".
--------------------------------------------------------------------------------
