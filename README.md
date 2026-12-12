# Sales Tracker

**Powiadomienia o sprzedaży i podsumowania – wszystkie Twoje kanały sprzedaży w jednym miejscu.**
*Sales notifications and summaries – all your sales channels in one place. English below.*

Sales Tracker to aplikacja na Windows, która działa w zasobniku systemowym i pokazuje powiadomienie przy każdej nowej sprzedaży (kwota, produkt, kraj kupującego). Zbiera sprzedaż z wielu serwisów, dzieli ją na rynek krajowy i zagranicę oraz tworzy tygodniowe lub miesięczne raporty PDF.

## Integracja z Allegro

### Jakie dane czyta aplikacja
Sales Tracker korzysta z oficjalnego [Allegro REST API](https://developer.allegro.pl/) **wyłącznie w trybie odczytu**, z jednym uprawnieniem:

| Uprawnienie | Do czego służy |
|---|---|
| `allegro:api:orders:read` | odczyt opłaconych zamówień: kwota, nazwy kupionych ofert, kraj dostawy |

Aplikacja **niczego nie zmienia** na koncie Allegro: nie wystawia ofert, nie zmienia statusów zamówień, nie wysyła wiadomości.

Używane metody API:
- `GET /order/events` (typ `READY_FOR_PROCESSING`) – wykrywanie nowych opłaconych zamówień,
- `GET /order/event-stats` – punkt startowy dziennika zdarzeń,
- `GET /order/checkout-forms/{id}` – kwota, oferty i kraj dostawy zamówienia.

Dane kupującego (imię, nazwisko, adres, e-mail, telefon) **nie są zapisywane** – aplikacja zapamiętuje tylko kwotę, walutę, nazwy ofert, kod kraju dostawy i datę zamówienia, lokalnie na komputerze użytkownika.

### Jak połączyć konto
1. W Sales Tracker otwórz **Ustawienia → Źródła sprzedaży**.
2. Na kafelku **Allegro** kliknij **Połącz**.
3. Otworzy się okno Allegro – zaloguj się i zatwierdź dostęp dla aplikacji „Sales Tracker” (logowanie urządzenia, OAuth `device_code`).
4. Po zatwierdzeniu aplikacja wczyta zamówienia z ostatnich 60 dni, a od tej chwili powiadamia o każdym nowym.

Aplikacja nie zna i nie zapisuje hasła do Allegro. Tokeny dostępu są przechowywane lokalnie, zaszyfrowane mechanizmem Windows (DPAPI).

### Jak odłączyć konto
- W aplikacji: na kafelku Allegro kliknij **Rozłącz** (tokeny są usuwane z komputera).
- Na Allegro: **Moje Allegro → Konto → Bezpieczeństwo → Powiązane aplikacje** – możesz w każdej chwili odebrać dostęp.

### Częstotliwość zapytań
Aplikacja sprawdza dziennik zdarzeń co 60 sekund (konfigurowalne, minimum 30 s) i pobiera szczegóły tylko nowych zamówień.

## Integracja z Shopify
- **Uprawnienie:** wyłącznie `read_orders` – odczyt zamówień (bez zmian w sklepie).
- **Pobierane pola:** numer i data zamówienia, kwota i waluta, nazwy i liczba produktów, kraj dostawy/rozliczenia. Aplikacja **nie** pobiera imion, nazwisk, adresów e-mail, telefonów ani dokładnych adresów.
- **Połączenie:** w Sales Trackerze wpisujesz adres sklepu (`nazwa.myshopify.com`) i klikasz „Połącz”; w przeglądarce zatwierdzasz dostęp w Shopify.
- **Odłączenie:** „Rozłącz” w aplikacji usuwa token z komputera; w panelu Shopify możesz też odinstalować aplikację (Ustawienia → Aplikacje).
- Zapytania: co 60 s (konfigurowalne), tylko zamówienia nowsze od ostatniego odczytu; przy pierwszym połączeniu historia z 60 dni.

## Inne źródła sprzedaży
Stripe i Stripe Express (Elgato Marketplace); kolejne serwisy w przygotowaniu.

<a id="prywatnosc"></a>
## Prywatność
- Dane sprzedaży (kwoty, produkty, kraje) są zapisywane **tylko na Twoim komputerze**. Tokeny dostępu są szyfrowane przez Windows (DPAPI).
- Serwer Sales Tracker (Cloudflare) służy wyłącznie do: sprawdzania licencji oraz pośredniczenia przy logowaniu do Allegro i Shopify (tam jest sekret aplikacji). Nie przechowuje zamówień ani danych klientów; token logowania Shopify trzyma najwyżej 15 minut, do odebrania przez aplikację.
- Nie sprzedajemy ani nie udostępniamy danych nikomu. Prośby o usunięcie danych od Shopify (webhooki RODO) są potwierdzane – po naszej stronie nie ma czego usuwać.
- Kontakt w sprawie danych: [Issues](https://github.com/CzeryGamer/sales-tracker/issues).

## Kontakt
Pytania i zgłoszenia: [Issues w tym repozytorium](https://github.com/CzeryGamer/sales-tracker/issues).

---

## English

Sales Tracker is a Windows tray app that shows a notification for every new sale and builds weekly/monthly PDF reports across sales channels.

**Allegro integration** uses the official Allegro REST API **read-only**, with a single scope `allegro:api:orders:read` (`GET /order/events`, `GET /order/event-stats`, `GET /order/checkout-forms/{id}`). It never modifies anything on the Allegro account. Only the amount, currency, offer names, delivery country code and order date are stored, locally on the user's computer; buyer personal data is not stored.

**Connect:** Settings → Sales sources → Allegro → *Connect*, then sign in and approve access in the Allegro window (OAuth device flow). **Disconnect:** click *Disconnect* in the app, or revoke access in Allegro account security settings at any time.

**Shopify integration** uses the Shopify Admin API with the single scope `read_orders` (read-only). It reads order number and date, total and currency, product names and quantities, and the shipping/billing country. It does **not** read names, emails, phone numbers or street addresses. Connect: enter your `store.myshopify.com` address in the app and approve access in your browser. Disconnect: *Disconnect* in the app and/or uninstall the app in Shopify admin.

<a id="privacy"></a>**Privacy:** sales data is stored only on the user's computer; access tokens are encrypted with Windows DPAPI. The Sales Tracker server (Cloudflare) only checks licenses and brokers the Allegro/Shopify sign-in (it holds the app secrets). It stores no orders or customer data; a Shopify sign-in token is kept for at most 15 minutes until the app picks it up. Data is never sold or shared. Shopify GDPR webhooks are acknowledged – there is nothing to delete on our side.

Contact: [GitHub Issues](https://github.com/CzeryGamer/sales-tracker/issues).
