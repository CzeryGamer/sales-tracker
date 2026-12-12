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

## Inne źródła sprzedaży
Stripe, Stripe Express (Elgato Marketplace), Elgato Maker Console; kolejne serwisy w przygotowaniu.

## Kontakt
Pytania i zgłoszenia: [Issues w tym repozytorium](https://github.com/CzeryGamer/sales-tracker/issues).

---

## English

Sales Tracker is a Windows tray app that shows a notification for every new sale and builds weekly/monthly PDF reports across sales channels.

**Allegro integration** uses the official Allegro REST API **read-only**, with a single scope `allegro:api:orders:read` (`GET /order/events`, `GET /order/event-stats`, `GET /order/checkout-forms/{id}`). It never modifies anything on the Allegro account. Only the amount, currency, offer names, delivery country code and order date are stored, locally on the user's computer; buyer personal data is not stored.

**Connect:** Settings → Sales sources → Allegro → *Connect*, then sign in and approve access in the Allegro window (OAuth device flow). **Disconnect:** click *Disconnect* in the app, or revoke access in Allegro account security settings at any time.

Contact: [GitHub Issues](https://github.com/CzeryGamer/sales-tracker/issues).
