```
       :global ssid [/ interface wireless registration-table print count-only]
       :if ( $ssid = 0) do={
           :put "restart wlan device"
           / interface wireless disable 0
           / interface wireless enable 0
       }
```