**Czech:**
*Tipy:*  
-  Sledování logu: `tail -n 10 -f /var/log/conkys`  
-  Načítání proměnných v `conky`:  
    V sekci `conky.config` přidat řádek  
    `template0 = "${if_existing /dev/shm/conkys/\\1/temp} \\1: ${tail /dev/shm/conkys/\\1/temp 1}°C${endif}"`  
    A v sekci `conky.text` už jen  
    `${template0 sdb}` pokud se chce sledovat teplota disku `sdb`. K ostatním diskům pokračovat analogicky. Pokud se používá čtení pomocí `hwmon` Je žádoucí kvůli zabránění duplicity hodnot přidat do databáze disku `conkys_data.conf` hodnotu **1** ve sloupci `ignorace`
-  Výpis teplot v terminálu:  
    `./conk_reader.sh` Dá se to využít na monitoring v i3bar/swaywm nebo při práci v terminálu.
-  Výpis teplot v terminálu včetně `nvme` disku:  
    nastavit souboru spustitelná práva `chmod +x hdd.sh` a pak už jen `./hdd.sh`. Výstup je kvůli kompatibilitě ve stejném formátu jako `hddtemp`.
-  Opět `conky` a parazitování na `hddtemp`:  
    Ujistěte se, že `hddtemp` neběží jako daemon. Přidejte spustitelná práva `chmod +x hdd.sh` a `chmod +x conkys_socket.sh`. Do sekce `conky.config` přidat řádek  
    `template0="${if_match \"${hddtemp \\1}\"!=\"N/A\"}\\1:${hddtemp \\1}°C ${endif}"`  
    Do sekce `conky.text` pak už jen stačí  
    `${template0 nvme0n1} ${template0 sda}` atd. Je žádoucí kvůli zabránění duplicity hodnot přidat do databáze disků `conkys_data.conf` hodnotu **1** ve sloupci `ignorace` nvme disků. Je možné to zakázat i podle `TYPE` disku.  
Pak stačí spustit `conkys_socket.sh`. Vyžaduje nainstalovaný `socat`. Pakliže je to to co se chce, je třeba si to nastavit na automatické spouštění při startu PC.
-  Jestli běží `conkys_socket.sh` může se přistupovat k teplotám i přez webový prohlížeč na adrese `127.0.0.1:7634`