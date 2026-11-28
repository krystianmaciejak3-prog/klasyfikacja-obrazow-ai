# Klasyfikacja obrazów AI – kot, pies, człowiek

## Opis projektu

Projekt wykonany w ramach kursu „Praktyczne AI w IT – lekcja 12”.

Celem projektu jest rozpoznawanie obrazów należących do trzech klas: kot, pies i człowiek, z wykorzystaniem uczenia maszynowego i transfer learningu.

## Wykorzystane technologie

- Python
- PyTorch
- Torchvision
- ResNet18
- Google Colab
- GPU NVIDIA T4
- Matplotlib

## Wyniki eksperymentów

| Zdjęcia na klasę | Epoki | Transfer learning | Wynik |
|---|---|---|---|
| 30 | 5 | Tak | 92,9% |
| 300 | 5 | Tak | 91,9% |
| 30 | 15 | Nie | 42,9% |
| 300 | 15 | Nie | 68,1% |
| 300 | 15 | Tak | 93,3% |

Najlepszy wynik eksperymentalny: 93,3%.

## Test modelu 2 na dodatkowych zdjęciach

- Liczba zdjęć: 10.
- Poprawne rozpoznania: 7.
- Błędne rozpoznania: 3.
- Skuteczność przed zastosowaniem progu: 70%.
- Próg pewności: 80%.
- Po zastosowaniu progu: 7 poprawnych rozpoznań i 3 poprawne odrzucenia.

## Ograniczenia i ryzyka

- Model rozpoznaje tylko trzy klasy.
- Może błędnie klasyfikować nieznane obiekty.
- Wysoka pewność nie gwarantuje poprawnej odpowiedzi.
- Należy przestrzegać zasad prywatności i praw do zdjęć.

## Uruchomienie projektu

1. Pobierz notatnik w formacie .ipynb.
2. Otwórz go w Google Colab.
3. Wybierz środowisko GPU T4.
4. Uruchamiaj komórki po kolei.
5. Prześlij zdjęcia do klasyfikacji.

## Pliki projektu

- Lekcja12_kot_pies_czlowiek.ipynb – kod, eksperymenty, wyniki i karta modelu.

Wagi modelu zapisano lokalnie w pliku kot_pies_czlowiek.pt.

## Wnioski

Transfer learning pozwolił uzyskać wysoką skuteczność klasyfikacji. Próg pewności ograniczył błędne odpowiedzi na badanej próbce, jednak konieczne są dalsze testy na większym zbiorze zdjęć. c[]222222222222222222223
