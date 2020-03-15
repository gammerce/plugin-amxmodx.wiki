Wraz z wersją pluginu [__3.10.0__](https://github.com/gammerce/plugin-amxmodx/releases/tag/3.10.0) zmienił się sposób konfiguracji serwera.

### Co nowego
Od teraz zamiast podawać dane do bazy danych, wystarczy podać adres sklepu i token serwera. Służą do tego poniższe CVARy
```
// Adres URL
sklepsms_url "https://przykladowy-adres-sklepu.pl"

// Token
sklepsms_token "unikalny-token-serwera"
```

Edytujemy plik: `cstrike/addons/amxmodx/configs/sklep_sms.cfg`
    
|Pole|Wartość|
|-|-|
|sklepsms_url| Należy podać pełny adres URL naszego sklepu np. `https://sklep.sklep-sms.pl`|
|sklepsms_token| Generujemy w zakładce **Serwery** w ACP. Przy danym serwerze należy rozwinąć listę akcji, a następnie wybrać opcję **Wygeneruj nowy token**. Przykładowy token: `deb1431060a0241525f3734e865b2650`|

---

Poniżej znajduje się przykładowy, prawidłowo wypełniony plik konfiguracyjny:
```
// ----------------------------------
// SKLEP SMS: - Plik Konfiguracyjny
// ----------------------------------

// Wlacza / Wylacza sklep
// 1 - wlaczony
// 0 - wylaczony
sklepsms_on "1"

// Lista komend oddzielonych przecinkiem, ktore mozna wpisac na chacie, w celu wyswietlenia menu sklepi
sklepsms_sklep_komenda "/sklepsms,/shopsms"

// Lista komend oddzielonych przecinkiem, ktore mozna wpisac na chacie, w celu przeladowania flag wykupionych w sklepie
sklepsms_przeladuj_komenda "/przeladuj"

// Lista komend oddzielonych przecinkiem, ktore mozna wpisac na chacie, aby zobaczyc swoje aktywne usługi
sklepsms_uslugi_komenda "/uslugi"

// Czy po uzyciu powyzszych komend wyswietla sie one w chacie
sklepsms_ciche_komendy "0"

// Wyswietlac informacje o sklepie na chacie?
sklepsms_info "1"


// #####################
// ###  Dane Sklepu  ###
// #####################

// Adres URL
sklepsms_url "https://sklep.sklep-sms.pl"

// Token
sklepsms_token "deb1431060a0241525f3734e865b2650"
```