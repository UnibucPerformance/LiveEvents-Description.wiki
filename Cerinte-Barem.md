 - [x] [User Stories](https://github.com/UnibucPerformance/LiveEvents-Description/wiki/User-Stories)
 - [x] Backlog creation:
   - [Backlog frontend](https://github.com/UnibucPerformance/LiveEvents-Flutter/projects/2)
   - [Backlog backend](https://github.com/UnibucPerformance/LiveEvents-Flask/projects/1)
 - [ ] Design/arhitectură/UML **!!urmează a fi descris!!**
 - [x] Source control: 
   - Proiectul se află în totalitate pe **Github** fiind împărțit în 2 repository-uri (din cadrul organizației [Unibuc Performance](https://github.com/UnibucPerformance)):
     - [FrontEnd](https://github.com/UnibucPerformance/LiveEvents-Flutter)
     - [BackEnd](https://github.com/UnibucPerformance/LiveEvents-Flask)
 - [x] Teste automate
   - Unit testing folosind [Flutter testing](https://flutter.dev/docs/testing)
     - Testare Add Events
     - Testare Get Friends
     - Testare Get User 
     - Testare Update location

    ```
    ➜  LiveEvents git:(main) ✗ flutter test test/unit_testing.dart
   00:05 +0 -1: LiveEvents Add Events [E]                                         
     Expected: <true>
       Actual: <Instance of 'NetworkError'>
     Cannot delete event

     package:test_api                                   expect
     package:flutter_test/src/widget_tester.dart 441:3  expect
     test/unit_testing.dart 47:7                        main.<fn>.<fn>

   00:11 +3 -1: Some tests failed.       
    ```
    
 - [x] Bug reporting
   - Trimitere detalii eroare de pe backend prin clasa [errors.py](https://github.com/UnibucPerformance/LiveEvents-Flask/blob/main/src/errors.py).
   - Afișare erori pe frontend (după fiecare request trimis) în clasa [network.py](https://github.com/UnibucPerformance/LiveEvents-Flutter/blob/main/lib/utils/network.dart).
 - [x] Folosirea unui build tool:
    - Pentru rularea aplicației am folosit build tool-ul **flutter** (comandă: ```flutter run```).
 - [x] Refactoring (minim 1), code standards:
   - Pe backend am implementat [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html).
 - [x] Design patterns:
    - Flutter MVC (*Model View Controller*)