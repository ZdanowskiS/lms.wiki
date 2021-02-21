Pozwala odbierać alerty z LibreNMS i wysyłać powiadomienia zgodnie z ustawieniami kolejki w LMS.
Na bazie nazwy host alub adresu ip zgłoszenia mogą być powiązane z urządzeniami w LMS
## Konfiguracja LMS
```
[librenms]
queue = <id kolejki>
recover = <ciąg wyróżniający informacje o rozwiązaniu problemu - recover>
```
Komunikacja dwustronna wymaga podania tokena i hosta. Obecnie brak funkcjonalności wykorzystujących tą możliwość.
## Konfiguracja LibreNMS
_Alerts-> Alert Transport_ - dodajemy transport API

1. API Method - POST lub GET, pamiętając o ograniczeniach GET pozwala użyć _api=1_ przewidziane w LMS. (zalecane POST)
2. API URL - adres www LMS
3. Options
```
api=1
librenmsapi=1
subject={{ $title }}
msg={{ $msg }}
hostname={{ $hostname }}
ip={{ $ip }}
timestamp={{ $timestamp }}
name={{ $name }}
category=<kategoria_zgłoszenia>
priority=<priorytet_zgłoszenia>
```
4. Auth Username - login do LMS
5. Auth Password - hasło do LMS