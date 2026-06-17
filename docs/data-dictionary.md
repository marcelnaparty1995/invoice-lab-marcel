# Słownik danych (data dictionary) — dane syntetyczne

## Invoices
| Kolumna     | Typ           | Opis                          |
|-------------|---------------|-------------------------------|
| InvoiceId   | int           | klucz faktury                 |
| CustomerId  | int           | FK do Customers               |
| Amount      | decimal(18,2) | kwota faktury                 |
| AmountPaid  | decimal(18,2) | wpłacono dotąd                |
| DueDate     | date          | termin płatności              |
| Status      | nvarchar(20)  | Open / Paid / Disputed        |

## Customers
| Kolumna   | Typ           | Opis                    |
|-----------|---------------|-------------------------|
| CustomerId| int           | klucz klienta           |
| Name      | nvarchar(200) | nazwa                   |
| Email     | nvarchar(200) | adres e-mail            |
| Language  | nvarchar(10)  | język maila (pl/en)     |
| OptOut    | bit           | rezygnacja z przypomnień|

## ReminderLog
| Kolumna   | Typ           | Opis                          |
|-----------|---------------|-------------------------------|
| InvoiceId | int           | FK do Invoices                |
| SentAt    | datetime      | kiedy wysłano                 |
| Level     | int           | poziom przypomnienia/eskalacji|
