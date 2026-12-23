---
title: "Przyjęcie wewnętrzne ręczne"
permalink: wms-reczny-pw.html 
---

Proces przyjęcia wewnętrznego ręcznego jest alternatywą dla [terminala rejestracji produkcji](/terminal) w qcadoo MES. Firmy, które mają małą produkcję i nie zależy im na dokładnym raportowaniu zleceń produkcyjnych, mogą wykorzystać aplikację *qcadoo WMS mobile* do przyjmowania wytworzonych wyrobów na stan. Proces zaczyna się w systemie qcadoo, gdzie utworzone musi zostać zlecenie produkcyjne. Dane zlecenie musi być zaakceptowane lub rozpoczęte. 

W aplikacji qcadoo WMS mobile wybierz **Przyjęcia > Przyjęcie wewnętrzne ręczne**:

{% include lightbox.html file="wmsPrzyjeciaPWDodajDokument.png" alt="Przyjęcie wewnętrzne ręczne - dodawanie dokumentu" caption="Przyjęcie wewnętrzne ręczne - dodawanie dokumentu" %}

Kliknij przycisk {% include inline_image.html file="przyciskWmsUtworzNowyPW.png" alt="Przycisk Utwórz nowy PW" %} i wskaż **numer zlecenia**, dla którego chcesz zaewidencjonować przychód magazynowy. Możesz wprowadzić dodatkowo **nazwę dokumentu**.

{% include callout.html content="Dokumenty, które nie zostały zatwierdzone, będą czekać na dalszą realizację w pierwszym ekranie procesu. Kliknij go i ukończ przyjęcie." type="warning" %}

Na tym etapie dokument PW utworzony zostanie w systemie qcadoo. Ma on *status = szkic* i *status WMS = w trakcie*. Wiadomo też, kto nad dokumentem pracuje w aplikacji - wszelkie dane odczytasz z *zakładki WMS* tego dokumentu.

Aby **dodać do dokumentu pozycję**, kliknij przycisk {% include inline_image.html file="przyciskWmsDodajPozycjeDokumentu.png" alt="Przycisk Dodaj pozycję dokumentu" %}, 

{% include lightbox.html file="wmsPrzyjeciaPWDodajPozycje.png" alt="Przyjęcie wewnętrzne ręczne - dodawanie pozycji do dokumentu" caption="Przyjęcie wewnętrzne ręczne - dodawanie pozycji do dokumentu" %}

<u>Koniecznie</u>:
- zeskanuj **produkt** lub wprowadź jego numer, kod EAN lub kod dodatkowy
- podaj **ilość wyprodukowaną** - podpowiemy ilość pozostałą do wytworzenia, zweryfikuj ją i ewentualnie popraw na właściwą.

{% include callout.html content="W [parametrach magazynu](/parametry-magazyn.html#wms-mobile) w zakładce WMS wskaż w polu **Konieczność skanowania w dokumentach przychodowych** czy produkt musi być skanowany z etykiety, czy może być wpisywany ręcznie." type="warning" %}

<u>Ponadto możesz wskazać</u>:
- **partię** wytworzoną,
- **datę ważności** wyrobu.

Przejdź do kolejnego ekranu klikając przycisk {% include inline_image.html file="przyciskWmsDalej.png" alt="Przycisk Dalej" %}. To ekran lokalizacji. Możesz podać: 
- **miejsce składowania** - podpowie się z *domyślnego miejsca składowania dla przyjęć wewnętrznych* podanego w [ustawieniach magazynu](/magazyny),
- **nośnik** - np. przez zeskanowanie kodu z [numerem nośnika](/numery-wlasne-palet) wygenerowanego z systemu qcadoo. Nośnik musi być wypełniony, gdy podane [miejsce składowania](/miejsca-skladowania.html#ręczne-wprowadzanie-miejsc-składowania) ma zaznaczony parametr: *składowanie na nośnikach*,
- **typ nośnika** - do wyboru typ zdefiniowany w systemie qcadoo w [słownikach](/slowniki).

Zapisz dane korzystając z przycisku {% include inline_image.html file="przyciskWmsZapisz.png" alt="Przycisk Zapisz" %}.

W analogiczny sposób wprowadź pozostałe produkty wytworzone w ramach tego zlecenia. Produkt musi być na liście zaplanowanych do wytworzenia w [szczegółowym zapotrzebowaniu zlecenia](/zmiana-stanu-zapotrzebowania) - może to być finalny produkt, finalny produkt dodatkowy lub odpad.

Po wprowadzeniu wszystkich pozycji przyszedł czas na **zatwierdzenie dokumentu**. Kliknij przycisk: {% include inline_image.html file="przyciskWmsZatwierdz.png" alt="Przycisk Zatwierdź" %}. W efekcie w systemie qcadoo dokument **PW został zaakceptowany**:

{% include lightbox.html file="wmsPrzyjeciePWdokumentWSystemie.png" alt="Przyjęcie wewnętrzne ręczne - dokument PW w systemie" caption="Przyjęcie wewnętrzne ręczne - dokument PW w systemie" %}

A w zleceniu produkcyjnym ustawiona została **ilość wyprodukowana** i wyliczony **procent wykonania**:

{% include lightbox.html file="wmsPrzyjeciaPWzlecenie.png" alt="Przyjęcie wewnętrzne ręczne - zlecenie produkcyjne" caption="Przyjęcie wewnętrzne ręczne - zlecenie produkcyjne" %}

Dodatkowe funkcje do wywołania z procesu przyjęcia wewnętrznego ręcznego to:
- **odłóż** - użyj, gdy potrzebujesz przerwy w realizacji. Wyjdziesz z dokumentu i będziesz mógł robić coś innego, ale dokument będzie miał zachowane pozycje już przyjęte i nadal będziesz do dokumentu przypisany,
- **rezygnuj** - użyj, gdy jednak nie chcesz realizować dokumentu. Rezygnacja spowoduje usunięcie dokumentu z systemu qcadoo.











