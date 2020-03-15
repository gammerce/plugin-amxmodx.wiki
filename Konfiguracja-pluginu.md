1. Edytujemy plik `cstrike/addons/amxmodx/configs/plugins.ini` i zaraz po pluginie amxbansa, lub innym wczytującym flagi graczy, dodajemy linijkę:
    ```
    sklep_sms.amxx
    ```
2. Edytujemy plik: `cstrike/addons/amxmodx/configs/sklep_sms.cfg`.
    
    |Pole|Wartość|
    |-|-|
    |sklepsms_url| Należy podać pełny adres URL naszego sklepu np. `https://sklep.sklep-sms.pl`|
    |sklepsms_token| Generujemy w zakładce **Serwery** w ACP. Przy danym serwerze należy rozwinąć listę akcji, a następnie wybrać opcję **Wygeneruj nowy token**. Przykładowy token: `deb1431060a0241525f3734e865b2650`|
