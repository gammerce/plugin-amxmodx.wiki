1. Edytujemy plik `cstrike/addons/amxmodx/configs/plugins.ini` i zaraz po pluginie amxbansa, lub innym wczytującym flagi graczy, dodajemy linijkę:
    ```
    shopsms.amxx
    ```
2. Edytujemy plik: `cstrike/addons/amxmodx/configs/shopsms.cfg`.
    
    |Pole|Wartość|
    |-|-|
    |shopsms_url| Należy podać pełny adres URL naszego sklepu np. `https://sklep.sklep-sms.pl`|
    |shopsms_token| Generujemy w zakładce **Serwery** w ACP. Przy danym serwerze należy rozwinąć listę akcji, a następnie wybrać opcję **Wygeneruj nowy token**. Przykładowy token: `deb1431060a0241525f3734e865b2650`|
