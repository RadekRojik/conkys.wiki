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