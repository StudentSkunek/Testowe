# Solvro — organizacja realizacji prac

**Demonstracja usprawnienia planowania i monitorowania prac z wykorzystaniem wybranych elementów Scruma oraz GitHub Projects.**

[Otwórz tablicę projektu](https://github.com/users/StudentSkunek/projects/7) · [Przeglądaj zgłoszenia](https://github.com/StudentSkunek/Testowe/issues) · [Karta Sprintu](https://github.com/StudentSkunek/Testowe/issues/7) · [Definition of Done](https://github.com/StudentSkunek/Testowe/issues/8)

Repozytorium towarzyszy pracy inżynierskiej dotyczącej usprawnienia organizacji realizacji prac w KN Solvro. Przykład obejmuje przygotowanie zadań, planowanie Sprintu, uzgadnianie odpowiedzialności i terminów, reagowanie na przeszkody oraz weryfikację rezultatów.

> **Charakter demonstracyjny**
>
> Zadania, wykonawcy oznaczeni jako Programista A, B i C, oszacowania oraz terminy są założeniami symulacji. Konfiguracja przedstawia propozycję rozwiązania; nie jest środowiskiem produkcyjnym Eventownika ani potwierdzeniem wdrożenia w zespole.

## Co przedstawia rozwiązanie?

- **Przygotowanie elementów Product Backlogu** — opisy zawierające cel, zakres, kryteria akceptacji i zależności.
- **Cel Sprintu i Sprint Backlog** — powiązanie celu z wybranymi pracami oraz planem ich wykonania.
- **Aktualizację planu** — uwzględnianie dostępności wykonawców, przeszkód i zależności między pracami.
- **Definition of Done** — propozycję wspólnych warunków jakości, uzupełniających kryteria akceptacji poszczególnych zadań.

GitHub Projects służy do prezentowania planu i postępu, a opisy zgłoszeń oraz komentarze przechowują szczegóły i historię ustaleń.

## Jak przejrzeć demonstrację?

1. **Zacznij od [karty Sprintu — #7](https://github.com/StudentSkunek/Testowe/issues/7).** Zapoznaj się z celem i planem, a następnie otwórz widok „Sprint — listopad 2026” na tablicy projektu.
2. **Prześledź zadania [API — #3](https://github.com/StudentSkunek/Testowe/issues/3), [dokumentacji — #6](https://github.com/StudentSkunek/Testowe/issues/6) i [formularza — #2](https://github.com/StudentSkunek/Testowe/issues/2).** Sprawdź kryteria akceptacji, zależności oraz komentarze opisujące zmianę dostępności i podział pracy.
3. **Porównaj plan w widokach „Roadmap” i „Obciążenie zespołu”.** Ustaw oś czasu na listopad 2026 r. Analizę tygodniowego planu i dostępności znajdziesz w [zgłoszeniu #5](https://github.com/StudentSkunek/Testowe/issues/5).
4. **Sprawdź [Definition of Done — #8](https://github.com/StudentSkunek/Testowe/issues/8).** Porównaj proponowane warunki ukończenia ze scenariuszem przy zadaniu #2. Historię testu automatycznych zmian statusu zawiera [zgłoszenie #4](https://github.com/StudentSkunek/Testowe/issues/4).

Do przeglądu wystarczy odczyt istniejących opisów, komentarzy i historii zmian.

## Mapa zgłoszeń

| Zgłoszenie | Zawartość | Rola w demonstracji |
| --- | --- | --- |
| [#2](https://github.com/StudentSkunek/Testowe/issues/2) | Dodawanie nowego uczestnika wydarzenia | Formularz, integracja z API i weryfikacja całej funkcjonalności |
| [#3](https://github.com/StudentSkunek/Testowe/issues/3) | Przygotowanie API do dodawania uczestnika | Implementacja i testy; przykład zmiany dostępności oraz korekty planu |
| [#6](https://github.com/StudentSkunek/Testowe/issues/6) | Przygotowanie dokumentacji API dodawania uczestnika | Praca wydzielona z zadania API w ramach podziału obowiązków |
| [#5](https://github.com/StudentSkunek/Testowe/issues/5) | Dostępność zespołu — 16–22.11.2026 | Zestawienie dostępności i analiza tygodniowego planu |
| [#7](https://github.com/StudentSkunek/Testowe/issues/7) | Karta Sprintu | Cel, wybrane prace i plan realizacji |
| [#8](https://github.com/StudentSkunek/Testowe/issues/8) | Definition of Done | Propozycja wspólnych warunków ukończenia |
| [#4](https://github.com/StudentSkunek/Testowe/issues/4) | Test zamknięcia i ponownego otwarcia zadania | Sprawdzenie automatycznych zmian statusu |

## Jak interpretować informacje?

- **Status** wskazuje etap pracy: Backlog, Ready, In progress, In review lub Done. Przynależność do miesięcznego Sprintu określa osobne pole „Sprint”.
- **Relacja zależności** wskazuje powiązanie między pracami. Jej opis wyjaśnia, która część zadania oczekuje na rezultat innej pracy.
- **Etykieta `blocked`** oznacza przeszkodę uniemożliwiającą zaplanowaną pracę. Nie zastępuje statusu realizacji.
- **Pole „Szacowany czas [h]”** dotyczy całego zadania. Porównanie z dostępnością tygodniową wymaga uwzględnienia podziału nakładu na tygodnie, opisanego w #5 i przy zadaniach. Zestawienia godzinowe są opcjonalnym wsparciem planowania.
- **Zgłoszenia organizacyjne i testowe** nie są wliczane do nakładu pracy nad funkcjonalnością. Prace nad produktem przedstawiają zadania #2, #3 i #6.

## Zasady pracy i dokumentacja

Skrócone zasady pracy znajdują się w opisie projektu GitHub Projects. Pełna instrukcja **SOLVRO Agile Playbook** stanowi załącznik 1 do pracy inżynierskiej, instrukcja dostępu — załącznik 2, a diagramy procesów — załącznik 3.

W repozytorium dostępny jest również [szablon opisu zadania](https://github.com/StudentSkunek/Testowe/tree/main/.github/ISSUE_TEMPLATE).

---

Opracowanie demonstracji: **Jakub Kwiecień** · Praca inżynierska · Politechnika Wrocławska
