# Dodawanie dropów w configu

Po pierwszym uruchomieniu w folderze **/plugins** pojawi się folder dDrops. Wejdź w niego, a później w plik **drops.yml**.

Każdy drop **musi** mieć 8 atrybutów:
- **ID** - dopilnuj, aby każdy kolejny drop miał o 1 wyższe ID od poprzedniego, rozpoczynając od 1
- **amount** - ilość danego przedmiotu
- **chance** - szansa na dany przedmiot
- **name** - nazwa przedmiotu, występuje w Gui Ustawień oraz w wiadomości po wydropieniu. Obsługuje kolory oraz dekoracje tekstu (Użyj &).
- **minY** - minimalny poziom Y, na którym można wydropić ten przedmiot.
- **maxY** - maksymalny poziom Y, na którym można wydropić ten przedmiot.
- **exp** - doświadczenie, które otrzyma gracz
- **dExp** - doświadczenie, które otrzyma gracz (poziomy pluginu, można je zobaczyć w Statystykach).

Przykładowy config:
```
drops:
  IRON_INGOT:
    id: 1
    amount: 1
    chance: 50.0
    name: 'Zelazo'
    minY: 0
    maxY: 255
    exp: 10
    dExp: 15
```
**UWAGA: Każdy przedmiot musi zostać zapisany WIELKIMI LITERAMI!**