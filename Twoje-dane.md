# Twoje dane

← [Start](Home)

Grać można bez konta. Co jest zapisywane tak czy inaczej:

- **imię, które podasz**, i identyfikator gracza — trzymane w Twojej przeglądarce (`localStorage`);
  imię trafia też na serwer, kiedy siadasz, i zostaje przy Twoim wpisie gracza;
- **stan stolika i czat** — na serwerze; stan znika razem ze stolikiem, ale **zakończone partie zostają na serwerze**,
  żeby gracze, którzy w nich grali, mogli je przejrzeć; czat jest usuwany **7 dni** po zakończeniu partii;
- **u dostawcy modeli językowych — tylko przy stoliku, przy którym gospodarz włączył rozmowę z
  botami:** wiadomości czatu tego stolika oraz stan partii potrzebny do rozmowy są wysyłane do naszej
  bramki, a z niej do modeli w usłudze AWS Bedrock w regionach Unii Europejskiej. Rozmowy
  z Brynhildr i z innymi postaciami botów, które mówią za pomocą modelu Claude, idą zamiast tego przez
  naszą bramkę do Anthropic, gdy każda osoba,
  której wiadomości są wysyłane, wyraziła zgodę na rozmowy z botami i potwierdziła, że jest
  pełnoletnia i przebywa w obsługiwanym regionie; Anthropic może przechowywać otrzymane dane przez
  ograniczony czas i przetwarzać je poza Europejskim Obszarem Gospodarczym, w tym w Stanach
  Zjednoczonych; chronią je wtedy standardowe klauzule umowne zatwierdzone przez Komisję Europejską,
  a trenować na nich modeli Anthropic nie może. Dla każdego gracza przy tym stoliku, który jest
  zalogowany na konto, wysyłany jest też zapis jego wcześniejszych zakończonych partii z tą samą
  postacią bota: daty, wyniki, rozstrzygnięcia oraz imiona pozostałych graczy w tych partiach;
  partie, które gracz usunął ze swojej listy, są pomijane. Nie są wysyłane Twój adres e-mail, hasło,
  identyfikator ani adres IP;
- **wspomnienia Brynhildr, wyszukiwane po znaczeniu:** każdy urywek jej wspomnień (z miejsc
  publicznych i z rozmów prywatnych) jest wysyłany jeden raz, bez loginu autora, przez naszą bramkę
  do modelu w AWS Bedrock w Unii Europejskiej (Frankfurt), i tylko wtedy, gdy jego autor — przy
  rozmowie prywatnej każda osoba z listy tego wspomnienia — ma włączone rozmowy z botami
  i zaakceptował obecne warunki. Obok urywka przechowywany jest liczbowy zapis jego znaczenia
  (około 1 KB), usuwany razem z nim. Przed jej myślą trafia tam też najwyżej 2 KB ostatnich
  wiadomości, które ją wywołały, na tych samych warunkach;
- **prawo powrotu** do stolika wygasa po **48 godzinach**, porzucone stoliki są sprzątane po
  **siedmiu dniach** (powiadomienie przychodzi 12, 4 i 1 godzinę wcześniej);
- **logi serwera** — nie są nigdzie wysyłane; hosting (fly.io) trzyma je przeszukiwalnie przez
  **7 dni** i żadnej dłuższej retencji nie deklaruje;
- **codzienna kopia wszystkich danych serwera** — tylko do odtworzenia serwera po awarii, usuwana
  po **45 dniach**; to, co usunięto w grze, może w kopiach zostać do 45 dni.

**Konto dokłada do tego, na serwerze:**

- **Twój adres, i nigdy jako adres.** Trzymany jest w postaci zwiniętej — HMAC-SHA-256 pod kluczem,
  który ma ten serwer — więc baza, która wyciekłaby, nie wyniosłaby żadnych adresów. Na tym skrócie
  opiera się i potwierdzenie adresu, i list, który wpuszcza Cię z powrotem, gdy zapomnisz hasła;
- **Twój login**, czyli imię, pod którym grasz;
- **Twoje hasło jako skrót**, nigdy samo hasło;
- **Twoje zdjęcie**, jeśli je dodasz;
- język, w którym czytasz, oraz kiedy konto powstało i kiedy było ostatnio używane;
- **co Żubr wie o tym, jak grasz** — gdy grasz na koncie przy stoliku z Żubrem, serwer zapisuje
  obserwacje Twoich ruchów (jak długo myślisz, ile płytek kładziesz, jak często wymieniasz albo
  pasujesz, jak długie są Twoje słowa), także z partii, które oglądać mogą tylko gracze. Żubr używa
  ich do wyboru ruchów; widzisz je tylko Ty, na karcie Żubra. Są przechowywane, dopóki jest konto;
  usunięcie partii z Twojej listy usuwa obserwacje z niej, a wyłączenie rozmów z botami ich nie usuwa;
- **prywatne wiadomości i notatki o innych graczach** — przechowywane, dopóki ich nie usuniesz;
  **nie są szyfrowane end-to-end**, więc operator i hosting mają techniczną możliwość ich odczytu.

Zalogowanie trzyma się na urządzeniu **30 dni** od ostatniego użycia. **Wyloguj się** kasuje to, co
trzymała ta przeglądarka — sesję, identyfikator, imię i zapisane partie.

**Usuń zdjęcie** zdejmuje zdjęcie z serwera, kiedy zechcesz. **Nie ma przycisku, który kasuje całe
konto**; jeśli tego chcesz, napisz — adresy są w [Kontakcie](Kontakt).

**To jest skrót.** Pełna lista — także czat na stronie startowej, nauka i trening, zgłoszenia i
pamięć botów — jest w **Warunkach korzystania**, punkty 8 i 9, a podstawy prawne i Twoje prawa,
w tym skarga do UODO, w punkcie 10 (link na dole strony startowej
aplikacji). Jeśli coś tu się z nimi nie zgadza, wiążą Warunki.

### Twoje zdjęcie

Dwie rzeczy o samym pliku:

- **Koło to sposób rysowania, a nie sposób przechowywania.** Z przeglądarki wychodzi kwadrat, w
  którym siedzi to koło, razem z rogami, a zaokrąglają go dopiero ekrany. Zdjęcie ma też własny
  adres, a ten adres ma każdy, kto zobaczył Twoją twarz.
- Leży **na serwerze**, przy koncie — nie w tej przeglądarce. To odwrotnie niż zapisane partie, o
  których aplikacja mówi *trzymane na tym urządzeniu*. Jest zapisane jako obrazek 256 × 256 i
  żadnego innego rozmiaru serwer nie przyjmuje.
