## Dokumentacja - ANRO ćwiczenie 1
Ten prosty program miał na celu zapoznanie się z podstawami pracy w środowisku ROS. Dzięki niemu poznaliśmy zasady działania środowiska, a w szczególności nauczyliśmy się korzystać z węzłów i opanowaliśmy komunikacje między poszczególnymi elementami środowiska.

## Pliki 

* talker.cpp - plik źródłowy w języku C++ do programu, który odczytuje stany odpowiednich przycisków klawiatury i na tej podstawie wysyła dane do środowiska żółwia
* package.xml - plik z informacjami o wykorzystanych bibliotekach, a także o twórcach i wersji
* turtlemimic.launch - plik zawierający dane potrzebne do uruchmienia środowiska żółwia i nawiązania z nim komunikacji
* coś jeszcze?

## Włączenie symulacji
Aby włączyć symulację należy wpisać kolejno następujące komendy 
    1. `cd ~/catkin_ws`
    2. `source devel/setup.bash`
    3. `roslaunch beginner_tutorials turtlemimic.launch`

## Sterowanie żółwiem
   * W aby pojechać do przodu.
   * S aby się cofnąć
   * A obrót counter-clockwise
   * D obrót clockwise
   * E exit


