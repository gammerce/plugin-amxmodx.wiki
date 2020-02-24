Wraz z wersją pluginu [__3.10.0__](https://github.com/gammerce/plugin-amxmodx/releases/tag/3.10.0) zmienił się sposób konfiguracji serwera.

### Co nowego
Od teraz zamiast podawać dane do bazy danych, wystarczy podać adres sklepu i token serwera. Służą do tego poniższe CVARy
```
// Adres URL
sklepsms_url "https://przykladowy-adres-sklepu.pl"

// Token
sklepsms_token "unikalny-token-serwera"
```

Adres URL - należy podać pełny adres URL naszego sklepu np. `https://sklep.sklep-sms.pl`

Token - można wygenerować w zakładce **Serwery** w ACP. Przy danym serwerze należy rozwinąć listę akcji, a następnie wybrać opcję **Wygeneruj nowy token**. Przykładowy token: `deb1431060a0241525f3734e865b2650`