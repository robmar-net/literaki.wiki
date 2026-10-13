# Twoje dane

← [Start](Home)

Grać można bez konta, a bez konta nic tutaj nie przeżywa stolika. Co jest tak czy inaczej:

- **imię, które podasz**, i identyfikator gracza — trzymane w Twojej przeglądarce (`localStorage`);
  imię trafia też na serwer, kiedy siadasz, i zostaje przy Twoim wpisie gracza;
- **stan stolika i czat** — na serwerze; stan **ginie razem ze stolikiem**, a czat jest usuwany
  **7 dni** po zakończeniu partii;
- **u dostawcy modeli językowych — tylko przy stoliku, przy którym gospodarz włączył rozmowę z
  botami:** wiadomości czatu tego stolika oraz stan partii potrzebny do rozmowy są wysyłane do
  usługi OpenRouter i do dostawców modeli, do których ona kieruje zapytania, wyłącznie w trybie bez
  zatrzymywania danych (zero data retention). Dla każdego gracza przy tym stoliku, który jest
  zalogowany na konto, wysyłany jest też zapis jego wcześniejszych zakończonych partii z tą samą
  postacią bota: daty, wyniki, rozstrzygnięcia oraz imiona pozostałych graczy w tych partiach;
  partie, które gracz usunął ze swojej listy, są pomijane. Nie są wysyłane Twój adres e-mail, hasło,
  identyfikator ani adres IP;
- **prawo powrotu** do stolika wygasa po **48 godzinach**, porzucone stoliki są sprzątane po
  **siedmiu dniach** (powiadomienie przychodzi 12, 4 i 1 godzinę wcześniej);
- **logi serwera** — nie są nigdzie wysyłane; hosting (fly.io) trzyma je przeszukiwalnie przez
  **7 dni** i żadnej dłuższej retencji nie deklaruje.

**Konto dokłada do tego, na serwerze:**

- **Twój adres, i nigdy jako adres.** Trzymany jest w postaci zwiniętej — HMAC-SHA-256 pod kluczem,
  który ma ten serwer — więc baza, która wyciekłaby, nie wyniosłaby żadnych adresów. Na tym skrócie
  opiera się i potwierdzenie adresu, i list, który wpuszcza Cię z powrotem, gdy zapomnisz hasła;
- **Twój login**, czyli imię, pod którym grasz;
- **Twoje hasło jako skrót**, nigdy samo hasło;
- **Twoje zdjęcie**, jeśli je dodasz;
- język, w którym czytasz, oraz kiedy konto powstało i kiedy było ostatnio używane.

Zalogowanie trzyma się na urządzeniu **30 dni** od ostatniego użycia. **Wyloguj się** kasuje to, co
trzymała ta przeglądarka — sesję, identyfikator, imię i zapisane partie.

**Usuń zdjęcie** zdejmuje zdjęcie z serwera, kiedy zechcesz. **Nie ma przycisku, który kasuje całe
konto**; jeśli tego chcesz, napisz — adresy są w [Kontakcie](Kontakt).

### Twoje zdjęcie

Dwie rzeczy o samym pliku:

- **Koło to sposób rysowania, a nie sposób przechowywania.** Z przeglądarki wychodzi kwadrat, w
  którym siedzi to koło, razem z rogami, a zaokrąglają go dopiero ekrany. Zdjęcie ma też własny
  adres, a ten adres ma każdy, kto zobaczył Twoją twarz.
- Leży **na serwerze**, przy koncie — nie w tej przeglądarce. To odwrotnie niż zapisane partie, o
  których aplikacja mówi *trzymane na tym urządzeniu*. Jest zapisane jako obrazek 256 × 256 i
  żadnego innego rozmiaru serwer nie przyjmuje.
