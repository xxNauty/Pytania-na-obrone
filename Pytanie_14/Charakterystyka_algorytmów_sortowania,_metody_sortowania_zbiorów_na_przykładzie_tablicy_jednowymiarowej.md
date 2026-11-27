# Parametry opisujące algorytmy sortowania
## Złożoność obliczeniowa
Określa, ile operacji musi wykonać algorytm, aby posortować określoną liczbę elementów. Pozwala oszacować, jak czas wykonywania algorytmu zmienia się wraz ze wzrostem liczby danych wejściowych. Najczęściej wyraża się ją za pomocą notacji dużego `O (Big O)`.

Przykładowe klasy złożoności:
- **O(1)** – stała liczba operacji, niezależna od liczby elementów.
- **O(log n)** – czas rośnie logarytmicznie.
- **O(n)** – czas rośnie liniowo wraz z liczbą elementów. (np. Counting Sort)
- **O(n log n)** – typowa złożoność wydajnych algorytmów sortowania. (np. Merge Sort)
- **O(n²)** – czas rośnie kwadratowo, co przy dużej liczbie elementów powoduje znaczne spowolnienie. (np. Bubble Sort)

W przypadku sortowania często rozpatruje się trzy przypadki:
- Najlepszy – najbardziej korzystne dane wejściowe.
- Średni – typowe dane wejściowe.
- Najgorszy – najbardziej niekorzystne dane wejściowe.

## Złożoność pamięciowa
Określa ilość dodatkowej pamięci operacyjnej (RAM), której algorytm potrzebuje do wykonania sortowania.

Przykładowo:
- **O(1)** – algorytm wykorzystuje stałą ilość dodatkowej pamięci, niezależnie od liczby elementów. (np. Selection Sort)
- **O(n)** – algorytm potrzebuje dodatkowej pamięci proporcjonalnej do liczby sortowanych elementów. (np. Merge Sort)

## Sposób działania
Określa mechanizm, według którego algorytm porządkuje elementy. Poszczególne algorytmy mogą wykorzystywać zupełnie inne podejścia.
Przykładowe sposoby działania:
- **Sortowanie przez porównywanie** – algorytm porównuje ze sobą elementy i na tej podstawie ustala ich kolejność (np. Bubble Sort, Quick Sort).
- **Sortowanie przez wstawianie** – kolejne elementy są umieszczane we właściwych miejscach w już uporządkowanej części zbioru (Insertion Sort).
- **Sortowanie przez wybieranie** – algorytm wyszukuje najmniejszy lub największy element i umieszcza go na odpowiedniej pozycji (Selection Sort).
- **Sortowanie przez scalanie** – zbiór jest dzielony na mniejsze części, które następnie są sortowane i łączone w uporządkowaną całość (Merge Sort).
- **Sortowanie pozycyjne** – elementy są porządkowane na podstawie kolejnych cyfr lub pozycji ich wartości (Radix Sort).

## Stabilność sortowania
Określa, czy algorytm zachowuje pierwotną kolejność elementów posiadających jednakową wartość klucza sortowania.
Przykładowo, podczas sortowania użytkowników po imieniu, w algorytmie stabilnym w przypadku trafienia na użytkowników o takim samym imieniu ich kolejność po każdym sortowaniu będzie taka sama. W przypadku algorytmów niestabilnych, ta kolejność może się za każdym razem zmieniać. 

Przykładowe algorytmy stabilne:
- Bubble Sort
- Insertion Sort
- Merge Sort
- Counting Sort
- Radix Sort

Przykładowe algorytmy niestabilne:
- Quick Sort
- Selection Sort
- Heap Sort
- Shell Sort
---
# Algorytmy sortowania – zasady działania
## Bubble Sort – sortowanie bąbelkowe
**Zasada działania:** Algorytm wielokrotnie przechodzi przez zbiór danych, porównując sąsiednie elementy. Jeżeli znajdują się w niewłaściwej kolejności, zamienia je miejscami. Proces jest powtarzany do momentu, aż wszystkie elementy będą uporządkowane.

**Przykład sortowania rosnącego:**

Dane początkowe: `[5, 2, 8, 1]`

1. Porównanie 5 i 2 – zamiana: `[2, 5, 8, 1]`
2. Porównanie 5 i 8 – bez zamiany.
3. Porównanie 8 i 1 – zamiana: `[2, 5, 1, 8]`
4. Kolejne przejście: `[2, 1, 5, 8]`
5. Ostatnie przejście: `[1, 2, 5, 8]`

W ten sposób największe elementy stopniowo przemieszczają się na koniec tablicy.

- Złożoność czasowa: O(n²), najlepszy przypadek O(n) przy optymalizacji.
- Złożoność pamięciowa: O(1).
- Stabilność: stabilny.

## Quick Sort – sortowanie szybkie
**Zasada działania:** Algorytm wybiera jeden element jako tzw. pivot (element osiowy), a następnie dzieli zbiór na dwie części:
- Elementy mniejsze od pivota.
- Elementy większe od pivota.

Następnie wykonuje tę samą operację rekurencyjnie dla obu części, aż wszystkie elementy zostaną uporządkowane.

**Przykład sortowania rosnącego:**

Dane początkowe: `[5, 2, 8, 1, 6]`

1. Wybór pivota, np. 5.
2. Podział na elementy mniejsze i większe: `[2, 1] | 5 | [8, 6]`.
3. Sortowanie lewej części: `[1, 2]`.
4. Sortowanie prawej części: `[6, 8]`.
5. Połączenie wyników: `[1, 2, 5, 6, 8]`.

- Złożoność czasowa: O(n log n) średnio, O(n²) w najgorszym przypadku.
- Złożoność pamięciowa: O(log n) średnio dla stosu rekurencji.
- Stabilność: niestabilny.

## Radix Sort – sortowanie pozycyjne
**Zasada działania:** Algorytm sortuje liczby na podstawie kolejnych cyfr, zaczynając zazwyczaj od najmniej znaczącej cyfry (jedności), a następnie przechodząc do dziesiątek, setek itd. Przy każdym etapie elementy są grupowane według aktualnie rozpatrywanej cyfry.

**Przykład sortowania rosnącego:**

Dane początkowe: `[42, 15, 23, 11, 34]`

1. Sortowanie według cyfry jedności: `[11, 42, 23, 34, 15]`.
2. Sortowanie według cyfry dziesiątek: `[11, 15, 23, 34, 42]`.

Wynik: `[11, 15, 23, 34, 42]`.

Ważne: sortowanie na każdym etapie musi być stabilne, aby algorytm zachował poprawną kolejność cyfr rozpatrywanych wcześniej.

- Złożoność czasowa: O(d × (n + k)), gdzie d to liczba cyfr, n to liczba elementów, a k to podstawa systemu liczbowego.
- Złożoność pamięciowa: O(n + k).
- Stabilność: stabilny (przy zastosowaniu stabilnego sortowania pomocniczego).

## Insertion Sort – sortowanie przez wstawianie
**Zasada działania:** Algorytm dzieli zbiór na część posortowaną i nieposortowaną. Pobiera kolejny element z części nieposortowanej i wstawia go na odpowiednie miejsce w części posortowanej, przesuwając większe elementy o jedną pozycję w prawo.

**Przykład sortowania rosnącego:**

Dane początkowe: `[5, 2, 8, 1]`

1. Pierwszy element (5) traktowany jest jako posortowany.
2. Pobranie 2 i wstawienie przed 5: `[2, 5, 8, 1]`.
3. Pobranie 8 – pozostaje na swoim miejscu: `[2, 5, 8, 1]`.
4. Pobranie 1 i wstawienie na początek: `[1, 2, 5, 8]`.

- Złożoność czasowa: O(n²), najlepszy przypadek O(n).
- Złożoność pamięciowa: O(1).
- Stabilność: stabilny.

## 5. Porównanie algorytmów

| Właściwość           | Bubble Sort      | Quick Sort              | Radix Sort      | Insertion Sort       |
| -------------------- | ---------------- | ----------------------- | --------------- | -------------------- |
| Złożoność średnia    | O(n²)            | O(n log n)              | O(d(n+k))       | O(n²)                |
| Złożoność pamięciowa | O(1)             | O(log n)                | O(n+k)          | O(1)                 |
| Stabilność           | Tak              | Nie                     | Tak*            | Tak                  |
| Główna metoda        | Zamiana sąsiadów | Podział względem pivota | Sortowanie cyfr | Wstawianie elementów |
*Radix Sort wymaga stabilnego sortowania pomocniczego.*