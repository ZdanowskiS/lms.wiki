Wtyczka pozwala odczytywać i wysyłać wiadomości z użyciem Gammu bez przechodzenia do Kalkuna.
## Konfiguracja
```
[gammudb]
ip = <ip bazy danych gammu>
type =mysqli
user =<login>
password =<hasło>
database =<nazwa bazy>

[sms]
service =smstools
sms.smstools_outdir = /var/spool/sms/outgoing
```
## Wysyłanie
Po zainstalowaniu _gammu-smsd-inject_ skrypt _inject-sms.pl_ będzie wysyłał pliki ze wskazanego katalogu jako sms.
## Odczyt 
W modułach dane są odczytywane bezpośrednio z bazy danych gammu.