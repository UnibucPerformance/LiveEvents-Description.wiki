 - [x] [User Stories](https://github.com/UnibucPerformance/LiveEvents-Description/wiki/User-Stories) (**19 reviews**).
 - [x] Backlog creation:
   - [Backlog frontend](https://github.com/UnibucPerformance/LiveEvents-Flutter/projects/2)
   - [Backlog backend](https://github.com/UnibucPerformance/LiveEvents-Flask/projects/1)
   <br>
   &nbsp;&nbsp;<img src='https://github.com/UnibucPerformance/LiveEvents-Description/blob/main/backlog.png' width="600">
 - [x] [Design/arhitectură/UML](https://github.com/UnibucPerformance/LiveEvents-Description/wiki/UML-arhitecture)
 - [x] Source control: 
   - Proiectul se află în totalitate pe **Github** fiind împărțit în 2 repository-uri (din cadrul organizației [Unibuc Performance](https://github.com/UnibucPerformance)):
     - [Frontend](https://github.com/UnibucPerformance/LiveEvents-Flutter)
     - [Backend](https://github.com/UnibucPerformance/LiveEvents-Flask)
 - [x] Teste automate
   - Unit testing folosind [Flutter testing](https://flutter.dev/docs/testing)
     - Testare Server funcțional 
     - Testare Add Events
     - Testare Remove Events
     - Testare Get Friends
     - Testare Get User 
     - Testare Update location
    <br>

    ```
    ➜  LiveEvents-Flutter git:(main) ✗ flutter test test/unit_testing.dart
       00:23 +6: All tests passed!           
    ```
    
 - [x] Bug reporting
   - Trimitere detalii eroare de pe backend prin clasa [errors.py](https://github.com/UnibucPerformance/LiveEvents-Flask/blob/main/src/errors.py).
   - Afișare eroare pe frontend (după fiecare request trimis) în clasa [network.py](https://github.com/UnibucPerformance/LiveEvents-Flutter/blob/main/lib/utils/network.dart).
   <br>
   &nbsp;&nbsp;<img src='https://github.com/UnibucPerformance/LiveEvents-Description/blob/main/alert.png' width="200">
 - [x] Folosirea unui build tool:
    - Pentru rularea aplicației am folosit build tool-ul **flutter** (comandă: ```flutter run```).
 - [x] Refactoring (minim 1), code standards:
   - Pe backend am implementat [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html).
   - Pe frontend am implementat [Effective Dart Style](https://dart.dev/guides/language/effective-dart/style)
 - [x] Design patterns:
    - Flutter MVC (*Model View Controller*)