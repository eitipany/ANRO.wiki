### Tomasz Ziemnicki
### Maciej Pawliński

## Anatomia Robotów ćwiczenie 3

W ramach zadania należało rozwiązać proste zadanie kinematyki manipulatora o 3 stopniach swobody na dwa sposoby: metodą analityczną z wyznaczeniem orientacji w postaci kwaternionów oraz przy pomocy biblioteki KDL.  

Zadanie miało na celu zapoznać nas z opisem robotów w urdf oraz z przeprowadzaniem prostych symulacji ruchu robotów wraz z wizualizacją. W tym celu stworzyliśmy dwa pliki : static.urdf oraz dynamic.urdf. Oba przedstawiają ten sam manipulator odpowiednio w ersji nieruchomej jak i dynamicznej.

Sterowanie robotem zostało zrelizowane przy pomocy joint_state_publisher, a wyświetlanie struktury manipulatora zaimplementowane zostało w programie rviz.

Dodatkowo stworzyliśmy program przekształcający pozycje w notacji dh na zapis roll-pitch-yaw.

Wizualizacja układu została zaimplementowana w programie Rviz, gdzie orientacje są reprezentowane przy pomocy strzałek, gdzie strzałka niebieska oznacza orientację wyznaczoną przy pomocy biblioteki KDL, a czerwona orientację wyznaczoną analitycznie.

## Uruchomienie:

roslaunch beginner_tutorials lab3.launch



## Wykresy:

### non-kdl:  

![](http://i.imgur.com/S7TqMh3.png)

### kdl:

![](http://i.imgur.com/hJwSgOT.png)

### całość:

![](http://i.imgur.com/AcBN4mM.png)

