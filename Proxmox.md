Umożliwia tworzenie/kasowanie, włączanie/wyłączanie maszyn wirtualnych na Proxmoxie. Kontenery (CT) są ustawiane z adresem ip i hasłem dla każdego klienta.
## Nowy węzeł
* nazwa - nazwa _noda_, musi być identyczna z nazwą widoczną w Proxmoxie
* realm - zależnie od konfiguracji, domyślnie _pam_ 
## Nowa oferta
* nazwa - dowolny ciag umożliwiający identyfikację
* typ - CT dla _container_, VM dla nowej wirtualki, VM Clone dla klona istniejącej wirtualki. Wybór tego ustawienia określa możliwości konfiguracji
* Clone -jedynie dla VM Clone, ID maszyny która zostanie sklonowana
* Net - jedynie dla CT _name=eth0,bridge=vmbr0,ip=%ipaddr/26,gw=192.1.1.1_ gdzie _%ipaddr_ zostanie zastąpiony przydzielonym adresem

## Nowa VM/CT
Możliwość dodania nowej maszyny wirtualna lub kontener jest dostępna w widoku klienta. Zostanie utworzona na bazie wybranej oferty. 
* nazwa - zostanie ustawiona jako nazwa widoczna w Proxmoxie
* adres ip - używane przy tworzeniu CT
* hasło - używane przy tworzeniu CT dla VM ma charakter notatki 