# ⚔️ Soulslike Simulator (prototyp)

## ⚠️ Ostrzeżenie zdrowotne (Epilepsja fotogenna)

Projekt ten zawiera szybko zmieniające się obrazy, migające światła oraz intensywne bodźce wizualne, które mogą wywołać napady padaczkowe lub inne objawy neurologiczne u osób z **epilepsją fotogenną** (nadwrażliwością na światło).

**Zalecenia przed uruchomieniem:**
* Jeśli u Ciebie lub w Twojej rodzinie występowały przypadki epilepsji, przed rozpoczęciem korzystania z aplikacji skonsultuj się z lekarzem.
* Korzystaj z programu w dobrze oświetlonym pomieszczeniu i zachowaj bezpieczną odległość od ekranu.
* **Natychmiast przerwij korzystanie** i skontaktuj się z lekarzem, jeśli zauważysz u siebie zawroty głowy, zaburzenia widzenia, drgania powiek lub mięśni, dezorientację bądź utratę świadomości.

Gra 2D w stylu soulslike/metroidvania inspirowana samouczkami z popularnych gier w tym klimacie. Idziesz w lewo, przebijasz się przez szkielety i walczysz z Wielkim Szkieletem.

**https://nonahex-4.github.io/soulslike-simulator-prototype/** – otwiera się od razu w przeglądarce, nic nie instalujesz. *(wczesny prototyp testowy)*

<img width="622" height="306" alt="image" src="https://github.com/user-attachments/assets/d2bd41af-e1f4-438e-9552-ab04a2f41146" />

## O co chodzi

Zaczynasz w samouczku, który uczy Cię podstaw ("Idź w lewo. Tak, w lewo."). Po przejściu przez bramę przebijasz się przez szkielety i trafiasz na arenę z bossem – **Wielkim Szkieletem (1000 HP)**.

Walka z bossem ma trzy fazy:
- **Faza 1:** Uderzasz w czaszkę opadającą na ziemię.
- **Tryb Piekielny (< 600 HP):** Boss odrzuca Cię i zrzuca z góry posiłki z mieczami oraz łukami.
- **Hiperpiekło (< 100 HP):** Scena dostaje szału, a boss wpada w panikę i zalewa arenę tsunami kości.

Grafika rysowana na `canvas` z kolorowych kropek/cząsteczek, z możliwością przełączania trybów wyświetlania w locie.

## Kilka wskazówek

- Przełącz **Tryb** w prawym górnym rogu (`PUNKTY` / `ASCII` / `GRIM` – zielono-czarna, cmentarna aura z nagrobkami i gęstą mgłą).
- Masz tylko 3 mikstury leczące na całe podejście.
- W ostatniej fazie nie stój w miejscu – arena jest szeroka nie bez powodu.
- Ktoś obserwuje walkę po pokonaniu bossa.

## Sterowanie

| Akcja | Klawiatura | Ekran (mobile) |
|---|---|---|
| Ruch lewo / prawo | `A` / `D` lub `←` / `→` | Wirtualny joystick |
| Skok / podwójny skok | `Spacja` | `Skok` |
| Unik | `F` | — |
| Atak | `R` | `Atak` |
| Kula ognia (-10 many) | `E` | `Magia` |
| Mikstura zdrowia (3x) | `Q` | `Mikstura` |

*(Po zakończeniu gry lub śmierci klawisz `R` / dotknięcie ekranu uruchamia ją ponownie).*

## Uruchomienie

Pobierz `index.html` i otwórz w dowolnej przeglądarce.

## Licencja

MIT. Szczegóły w pliku `LICENSE`.
