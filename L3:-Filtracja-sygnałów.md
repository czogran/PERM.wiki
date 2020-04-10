# Zadanie 1 -  filtry z oknem sinc

Badany przez nas sygnał miał częstotliwość próbkowania fs=44,1 kHz.

## Zarejestrowany sygnał
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad1_sygnal.jpg)

## Spektrogram zarejestrowanego sygnału
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad1_spektrogram.jpg)

## Spektrogram sygnału przefiltrowanego filtrem LP (<0.5 kHz)
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad1_LP.jpg)

## Spektrogram sygnału przefiltrowanego filtrem BP1 (0.5 - 1.5 kHz)
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad1_BP1.jpg)

## Spektrogram sygnału przefiltrowanego filtrem BP2 (1.5 - 3.5 kHz)
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad1_BP2.jpg)

## Spektrogram sygnału przefiltrowanego filtrem BP3 (3.5 - 7.5 kHz)
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad1_BP3.jpg)

## Spektrogram sygnału przefiltrowanego filtrem HP (>7.5 kHz)
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad1_HP.jpg)


# Zadanie 2 - filtry rekurencyjne

Badany przez nas sygnał miał częstotliwość próbkowania fs=44,1 kHz.

## Charakterystyka rekurencyjnego filtru LP
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad2_LP.jpg)

## Charakterystyka rekurencyjnego filtru BP1
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad2_BP1.jpg)

## Charakterystyka rekurencyjnego filtru BP2
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad2_BP2.jpg)

## Charakterystyka rekurencyjnego filtru BP3
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad2_BP3.jpg)

## Charakterystyka rekurencyjnego filtru HP
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad2_HP.jpg)

# Zadanie 3 - wyznaczanie odległości do przeszkody

W celu wyznaczenie odległości do przeszkody wykorzystaliśmy filtr BP z zadania 1. Określiliśmy pasmo przenoszenia <35kHz, 45kHz> wokół interesującej nas częstotliwości 40 kHz.

Przefiltrowaliśmy otrzymany sygnał filtrem BP i na wyjściu zaobserwowaliśmy 8 impulsów. Ustalenie czasu, po którym pojawił się pierwszy z impulsów (62,98 ms) pozwoliło nam na wyznaczenie odległości do przeszkody (10.8 m).

## Sygnał zarejestrowany i sygnał przefiltrowany
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad3_przefiltrowany.jpg)

## Spektrogram sygnału zarejestrowanego
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad3_niefiltrowany.jpg)

## Spektrogram sygnału przefiltrowanego
![](https://github.com/czogran/PERM/blob/master/PROJECT2/rysunki/zad3_spektrogram.jpg)