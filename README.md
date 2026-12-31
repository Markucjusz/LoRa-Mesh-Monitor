# LoRa Mesh Monitor

**Projekt do rejestrowania i analizowania zasięgu oraz połączeń w sieciach LoRa Mesh.**

[🌐 Moje portfolio — Project Lab](https://markucjusz.github.io/Project-Hub/) · [💻 Repozytorium na GitHubie](https://github.com/Markucjusz/LoRa-Mesh-Monitor)

## Cel projektu

LoRa Mesh Monitor ma pomagać w obserwowaniu działania sieci LoRa Mesh, zapisywaniu pomiarów zasięgu i połączeń oraz analizowaniu ich w czasie. Projekt jest rozwijany etapami — najpierw jako narzędzie do własnych testów terenowych, z myślą o możliwości bezpiecznego udostępniania wybranych, zanonimizowanych danych.

## Kierunek rozwoju

- **MeshCore — pierwszy priorytet integracji**, ponieważ na obecnym etapie testów to właśnie w tej sieci uzyskiwane są częstsze obserwacje.
- **Meshtastic — przewidziane wsparcie** w dalszym rozwoju; nie jest wykluczone z zakresu projektu.
- Rejestrowanie pomiarów zasięgu, jakości i dostępności połączeń.
- Wizualizacja wyników i obserwacji w czasie.
- Prywatność jako domyślna zasada: kontrola nad tym, które dane pozostają lokalne, a które mogą być udostępnione publicznie.

## Sprzęt testowy

Pierwszym urządzeniem wykorzystywanym w testach jest **Heltec V4** z anteną zewnętrzną i modułem GPS. Szczegóły integracji i sposób pozyskiwania danych będą doprecyzowywane w kolejnych etapach.

## Status

Projekt znajduje się na wczesnym etapie przygotowania architektury i testów integracyjnych. README opisuje aktualny kierunek, a nie deklaruje jeszcze gotowych funkcji aplikacji.

## Prywatność i bezpieczeństwo danych

Dane lokalizacyjne, identyfikatory urządzeń i szczegóły infrastruktury sieciowej wymagają ostrożnego traktowania. Publiczne udostępnianie pomiarów powinno odbywać się wyłącznie po świadomej decyzji użytkownika i po usunięciu lub uogólnieniu informacji, które mogłyby ujawnić prywatną lokalizację albo identyfikatory urządzeń.

---

*Projekt rozwijany eksperymentalnie — od testów sprzętowych i integracji, przez model danych, po przyszły interfejs monitorowania.*
