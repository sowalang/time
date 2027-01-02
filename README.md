# time

Biblioteka w języku [Sowa](https://github.com/sowalang/sowa): terminy, różnice dat i strefy czasowe.

**Wersje 0.x są próbne.** Funkcje i typy mogą się zmienić w każdej wersji. Biblioteka wymaga Sowy 0.3.2.

```sh
sowa add https://github.com/sowalang/time
```

## Jak użyć

Termin płatności i liczba dni po terminie:

```
fn due_on(issued_on: Date) -> Date
  return time.add_days(issued_on, 14)

fn days_late(due_on: Date, today: Date) -> Int
  return max(0, time.days_between(due_on, today))
```

Godzina u odbiorcy. Strefę wystarczy wczytać raz, na początku programu, a potem przekazywać ją do funkcji:

```
fn main(clock: Clock, terminal: Terminal)
  warsaw = time.zone("Europe/Warsaw") as time.Zone
  terminal.write(to_string(time.to_local(clock.utc(), warsaw)) + "\n")
```

**Chwilę bierz z `clock.utc()`, a nie z `clock.now()`.** `clock.now()` daje godzinę w strefie komputera, a funkcje ze strefami i `to_unix` liczą od UTC. W bazie też trzymaj czas w UTC, a na strefę zamieniaj go dopiero przy pokazywaniu.

| Chcę | Funkcja |
|---|---|
| datę za 14 dni albo sprzed 14 dni | `add_days` |
| ile dni jest między datami | `days_between` |
| ten sam dzień za miesiąc | `add_months` |
| dzień tygodnia | `weekday` |
| datę z chwili, chwilę z daty | `date_of`, `midnight` |
| chwilę za godzinę, ile minęło sekund | `add_seconds`, `seconds_between` |
| sekundy od 1970 roku, np. do tokenu JWT | `to_unix`, `from_unix` |
| godzinę w innej strefie | `zone`, a potem `to_local` |
| chwilę w UTC z godziny wpisanej przez człowieka | `zone`, a potem `to_utc` |

Wszystkie funkcje opisuje [src/time.sowa](src/time.sowa).

## Co warto wiedzieć

- **`time` to w aplikacji zajęta nazwa.** Zmienna i parametr nie mogą się tak nazywać, bo `sowa check` zgłasza błąd `time to nazwa biblioteki z [libraries]; zmień nazwę`. Nazwij chwilę np. `now` albo `sent_at`. Pole rekordu i argument mogą nazywać się `time`.
- **31 stycznia i miesiąc to 28 lutego.** Kolejne terminy licz więc zawsze od pierwszej daty: `add_months(start, 2)`, a nie dwa razy po miesiącu, bo wtedy zamiast 31 marca wychodzi 28 marca.
- **Jesienią jedna godzina się powtarza.** 31 października 2027 o 2:30 jest w Warszawie dwa razy. `to_utc` wybiera pierwszy.
- **Wiosną jednej godziny nie ma.** 28 marca 2027 o 2:30 zegary w Warszawie pokazują już 3:30 i tak liczy to `to_utc`.
- **Daty są z lat 0–9999.** Wynik spoza nich kończy program błędem.
- **Strefy są w bibliotece**, a nie w systemie, więc program działa tak samo na każdym komputerze. Dane to [baza IANA](https://www.iana.org/time-zones), wydanie 2026f, z całą historią zmian. Gdy jakiś kraj zmieni czas, trzeba wydać nową wersję biblioteki.
- Program, który używa stref, jest większy o 0,2–0,4 MB.

## Czego nie ma

- Dni roboczych i świąt.
- Dat zapisanych słowami i w innych formatach niż `RRRR-MM-DD`.
- Strefy komputera i skrótów stref, np. CET.
- Ułamków sekundy, bo `DateTime` ich nie ma.

## Zmiany w bibliotece

```sh
sowa check
sowa test
sowa review --base main
```

Wynik tych poleceń wklej do opisu PR. Resztę opisu, czyli co ma przejrzeć człowiek, tłumaczy [Opis PR w Sowie](https://github.com/sowalang/sowa/blob/main/docs/pull-requests.md).

Nowe wydanie bazy stref wczytuje [tools/zones](tools/zones/README.md).

Wersja to tag `vX.Y.Z`. Wydanego tagu się nie przesuwa: programy mają w `sowa.toml` hash plików i odrzucą inną treść. Poprawka to zawsze nowa wersja.

## Licencja

[MIT](LICENSE). Baza stref IANA należy do domeny publicznej.
