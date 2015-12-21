# Szkolenie Spring

- repo: 

    `https://github.com/alapierre`

    `https://github.com/alapierre/asseco_2015_12_14`


## Dzień 1 - Spring4 podstawy (DI/IoC)

- źródła : branch '_**lab01**_'

- należy używać Springowego **REST** zamiast Jersey, bo jest pełne wsparcie

- **OAuth** - narzędzia do zabezpieczania (security) z wykorzystaniem tokenów, dane użytkownika trzymamy w tokenie, dane mozemy cache'owac, wykorzystywany jest specjalny handshake

- **Terrakota** - umożliwia klastrowanie JVM'ów, odpalanie wątków na różnych na róznych maszynach, ale są one traktowane jako jeden JVM
 
- Apache Hadoop - dobra integracja ze Spring

- **WebFlow** - modelowanie np. zgłaszenie szkody, brak persystencji, modelowanie flow dla jednego usera, ktory przechodzi cały flow od poczatku do konca

- **jBPM** - dla systemów WorkFlow, alternatywa dla WebFlow, dane są persystowane, różne role, różny czas wykonania

- usługi: contract first(zaczynamy od xmli), lepsze podejscie service first

- **Spring Batch** : przetwarzanie danych w trybie wsadowym (ETL), inicjalizowanie danych jakimis danymi z 1 do 2 systemu, dane wyciagane z bazy danych lub pliku (txt, xml),
możliwość zrównloleglenia na kilka watków, wiele konektorów (excel,xml, txt)

- **Spring Integration** - umożliwia uproszczone wsparcie, lepiej używać **Camel'a**

- Spring Worflow - do rozbudowy, Activity lepiej używać

- odchodzi się od _obiektów sesyjnych_ - jest problem z klastrowaniem, replikacją sesji, teraz replikacja sesji to nie jest problem

- **profilowanie **-  wczesniej przez konfigurcyjne descryptory w xml, ale np. zapis propertiesów w bazie danych, zapisywane w sesji podczas logowania uzytkownika, przeładowywane automatycznie, bez restartu aplikacji

- projekt: mamy master pom.xml oraz podrzędne

- **SVN vs GIT**: w gicie mamy kopie repozytorium, lokalna kopia repozytorium, zaletą gita jest szybkie przełaczanie miedzy branch'ami

    - **git** stach/unstach - schowek w git

- adnotacja component scan automatycznie dodaje annottion-config

- dodawanie placeholderow:

    `<context:property-placeholder location="system.properties"/>`

    `@Value("${city}")`

    `private String city;`

- preferowane dodawanie adnotacji @Autowired w seterach, a nie konstruktorach, bo za dużo zmiennych dodajemy

- dodawanie kolejnych plikow konfiguracyjnych xml w kontekscie przez:

    `<import resource="" />`

- dodawanie obiektów specjalnych: 

    - implementacja **BeanPostProcessor**() 

        - metody postProcessBeforeInitialization()/postProcessAfterInitialization mają zwracać Object bo inaczej nie dodamy do kontekstu springa)

- **jvisualvm** - narzedzie do monitorowania JVM - minitorowanie CPU, stos, dodawanie MBeanów - trzeba dodać Plugin

- zamykanie kontekstu springa: AbstractApplicationContext, context.registerShutdownHook();

- można ustawic w konfiguracji xml jak ma się nazwywaćdomyslna nazwa metody init/destroy - per cały kontekst srpinga/ lub per bean

- konwertery (edytory): extendts **PropertyEditorSupport **(setAsText(), setValue())

- **@Value** bierze jako pierwsze, olewa/nadpisuje wartosci z xml/adnotacji

***

## Dzień 2 - JPA

- źródła : branch '_**lab02**_'

- python: 

    http://workshop-python.readthedocs.org/en/latest/

    http://www.infoq.com/presentations/dynamic-static-typing

- jeżeli ze schemy (plik konfiguracyjny xml) usuniemy końcówkę z wersja, będzie korzystał z najnowszej

- dla plikow property nadajemy nazwy zgodnie z nazwami modułów , jeżeli odwołujemy się przez classpath, aby nie bylo nadpisywania/korzystania ze zlych plikow

- emmbedded data source - do testow, staruje wraz z uruchomieniem aplikacji

- definicja **Spring Data**

    <jpa:repositories base-package="pl.sages.spring.lab.dao"/>

- zalecana definicja **Entity Managera** - cała definicja w kontekście Springa, bez tworzenia pliku persistence.xml,
Spring tworzy ten plik w locie

- starajmy się nie definiować Dialektu w Entity Managerze

- nie ustawiac typu bazy danych w **Entity Managerze** - konsola JPA w Idea ma z tym problemy

- bazy embedded: 

    - **Derby** (działa też w inny trybach: server, pełni funkcjonalna), 

    - **H2**(polecana, pozwala na wyszikwanie pełnotekstowe), 

    - **HSQL**(ma journale - trzyma informacje w pamieci, bezpieczne, baza przy zamykaniu moze zapisywac dane w journalu, dane pliku trafiaja to pliku *.sql i dane moga byc wykorzystywane jako dane wsadowe)  

- polecany PostgreSQL od MySQL

- **ElasticSearch** - zaimplementowan skomplikowane algorytmy porównywania znaków,

- wyświetlanie zapytań (należy ustawic dla hibernate, nie dla springa, dodano też formatowanie)

    `<property name="jpaVendorAdapter">`

        `<bean class="org.springframework.orm.jpa.vendor.HibernateJpaVendorAdapter">`

            `<!--<property name="generateDdl" value="true" />-->`

            `<property name="showSql" value="true"/>`

        `</bean>`

    `</property>`

    `<property name="jpaProperties">`

        `<props>`

            `<prop key="hibernate.hbm2ddl.auto">create</prop>`

            `<prop key="hibernate.format_sql">true</prop>`

        `</props>`

    `</property>`

- Silniki bazy danych **ORM**: 

    - **Oracle TopLink** (open source: **Eclipse Link**), 

    - **Hibernate**, 

    - **Apache iBatis**, 

    - **JDO** (Java Data Objects), 

- Hiberanate-JPA vs Hibernate-sessionFactory: wolniej działają zapytania w JPA niż na session-factory, jest dedkowany most dla JPA który zwalnia, wbudowany na session jest szybszy, Spring Data działa tylko dla JPA (!), 

- wybierajmy adnotacje JPA zamiast Hibernate, jest czytelniej i uniwersalniej, chyba, że w JPA czegos nie ma,
**Java Validation** mozemy rozszerzyc np.**Hibernate Validator**

- konfiguracje związane z mapowaniem, wczesniej w plikach xml (*.hbm), aktualnie w plikach java, doclety

- Spring Roo - w nim obiekty zawierają metody do

- stosujmy ORM, aktualnie rzadko ORM powoduje problemy, który nie dałoby się rozwiazać (napisanie query w inny sposób, second level cache, zmiana modelu - adnotacje)

- zapytania JPA: 

    - **JPQL**(JPA Query Language), 

    - **Criteria API**, 

    - SQL (**Nativie SQL**, specyficzne funkcje nieimplementowane w JPQL, można czasami sporo przyspieszyc np.pobranie dwóch kolumn, nie wszystkich z tabeli - można oczywiście użyć tutaj JPQL z nowym obiektem/wrapperem agregujecym np.tylko te dwie kolumny)

- **Naming Query** - zapytania w meta-danych, zapytania bedą sie szybciej wykonywac bo zapytania są juz przygotowane,
JPQL nie musi juz tego robić, zapytania są przygotowane podczas startowania aplikacji, weryfikowana jest poprawnosc SQL przy startowaniu aplikacji czy nie ma błędu składniowego(zaleta)

- jezeli klucz ma wartosc NULL (lub 0) - oznacza to nowy obiekt, jezeli klucz istnieje obiekt istnieje, mozna wykonac update

- Encje posiadają identyfikatory, to odróznia je od zwykłych encji

- zalecane uzywanie automatycznie generowanych identyfikatorow

- generacja kluczy SEQUENCE: 

    - niebezpieczeństwo istnienia tych samych kluczy przy własnej implementacji, lepiej generować z poziomu entity menagera, wykorzystywane przy wielokrotnym wstawianiu elementów do bazy danych

    - normalnie SEQUENCE - generuje sekwencje id dla każdej tabeli

    - SEQUENCE.AUTO - wtedy SEQUENCE jeden dla wszystkich tabel

- OneToOne - nie działa Lazy

- strona właścicielska - dodajemy 'mappedBy'

- klasy powinny miec hashCode() i equals() jezeli uzywaja kolekcji hashujacych

- idea - akstracka interfejsu z implementacji (dla DAO)

- persist() - dostajemy id od razu, merge() działa inaczej, id dostaniemy dopiero po zakomitowaniu transakcji

- dodajemy w log4j.properties '_log4j.logger.org.hibernate.type=TRACE_' - wyswietla wartosci argumentow zapytan SQL z Hibernate

- projekt 'https://github.com/alapierre/hibernate-forms' - przykład dla złożonych kluczy

- **LocalEntityManagerFactoryBean** - enitity manager zarządzany przez wymaga pliku persistence.xml

- **LocalContainerEntityManagerFactoryBean** - enitity manager zarządzany przez kontener, kontenerem może byc sam kontekst Springa, entity manager zarządzalny przez Springa, nie wymaga pliku persisntence.xml

- **SharedContainerEntityManagerFactoryBean** - enitiy manager zarządzany przez serwer JEE (JBOSS)

- uwaga: autoinkrementowane indeksy, w testach, poza transakcja sa inkrementowana

- **Cache** : używać produkcyjnie **EHCache**- wspiera klastrowanie (można korzystać z tego samego cache' na różnych stacjach roboczych, bez dostępu do bazy danych bezpośrednio, przyspiesza dostep do danych które sa pobierane bezposrednio z cache)

- bazy nierelacyjne: 

    - **MongoDB**(dokumentacyjna) - użycie: 1)przechowywanie indeksów pełnotekstowych (dobra integracja z lucene/solr) 2) polisy ubezpieczeniowe (różny, zmienny model), dla schematów zmiennych

    - **Redis**(para klucz-wartość) - wykorzystywany  do przechowywania danych w cache, wykorzystywane do synchronizacji statusów użytkownikow, wspiera klastrowanie

    - **Neo4j**(grafowa: node'y i relacje) - dla skomplikowanych relacji (bez JOIN'ów), szybkie przejscia po drzewku

***

## Dzień 3 - Spring Data

- źródła : branch '_**lab02**_', '_**spring-aspect**_', '_**spring-mvc**_', '_**spring-boot**_'

- Spring Data: dodanie dependencji do mavena, konfiguracja w kontekscie Springa

    `<jpa:repositories base-package="pl.sages.spring.lab.dao"/>`

- implementujemy w DAO: **CrudRepository** lub **JpaRepository** (ma flush'a)

- SpringData - automatycznie dodaje @Transactional, automatycznie tworzy transakcje, nie zwalnia nas z pamietania i dodawania na serwisach adnotacji @Transactional

- Spring Data - działa zagnieżdżanie zapytań np. Invoice(pole seller)->Contact(pole address)->Address(pole city): findBySellerAddressCity()

- baza danych **DERBY** - jest wrzucona z każdą wersja javy: _jdk/db/bin/startNetworkServer.bat_ (wersja 10.10.1.3)

    `jdbc.url=jdbc:derby://localhost:1527/crm;create=true`

(_https://db.apache.org/derby/releases/release-10.12.1.1.cgi_)

- idea: konfiguracja bazy danych
    
    `-> Database: ustawiamy typ Data Source oraz Table Editor`
    
    `Project Settings -> Facets -> JPA -> ustaw Default JPA Provider: Hibernate`

    `-> View->Persistence- > na entity maneger wybieram Assign Data Source; wybieramy teraz -> Console (JPA Console)`

po podpieciu bazki DERBY można używać podpowiadanie metod w DAO dla Spring Data

- **Criteria API**: nie trzeba sklejać zapytań, budowanie dynamiczne zapytań, budowanie SQL na podstawie co użytkownik może wyklikać, nie wiadomo co user moze zapytać(ankieta), wtedy przydaje sie Criteria API

- **AngularJS** - problem z listami, za dużo elementów (zmiana na zwykłe listy jquery: **datatables.net**, ma szybkie wyszukiwanie, można ładować po stronie gdy jest dużo danych)

### **AOP**

- w Springu aspekty działają przez proxy, tworzone jest proxy(posrednik) króry bada interfejs, w proxy dodajemy nowe metody, obiekt proxy deleguje poźniej wykonanie to właściwego obiektu (target, implemetacja interfejsu)

- nie można dodawać aspektów do PÓL, tylko do metod

- inna możliwość niż proxowanie: 

    - 1)w procesie kompilacj (trzeba miec specjalny kompilator) 

    - 2) przez classloader(podczas ładowania klas, wymaga specjalnego classloadera), 

    - 3) przez CGLIB (wymaga tylko CGLIB'a w classpath)

3) rozwiązanie jest najlepsze

- zawsze w Springu odwołujemy się przez **interfejsy** nie przez **implementacje**(proxy AOP dodaj na przykład rzeczy to interfejsu, a nie do implementacji)

- dodawanie aspektów proxy tworzy z obiektu PROXY, czyli 1) dla właczonego aop a.class (=$Proxy) 2) dla wyłączonego aop a.class (aImpl.class)

- JAVA9: **Dynamic Code Evolution VM** -> Binaries: zmiana klas w locie bez restartu serwera, ma stać się cześcią javy, wersja 0.2, nie rozwija się(lobbing?), działa w ramach JVM'a

- **Spring loaded** - działa ze Spring Boot, oczywiście gorzej działa niz JRebel

### **Spring MVC**

- 3 warstwowa struktura, warstwa klienta(cienki/gruby klient), warstwa komunikacji/serwisów (REST,...), warstwa logiki biznesowej

- Kontroler - serwisy, zawiera logikę biznesową, Model, Widoki

- Wzorzec Front Controller, Dispatcher Servlet

- mozna przyspieszyć dzialanie przez uzycie artefaktu **maven**'owego

    repo: _**https://github.com/SoftProject/commons-archetypes**_

    1. Sklonować repo

    2. File->New->Project->Maven-> Dodaj artefakt mvn-spring-data podając nazwe pakietu i numer wersji

    3. Dodaj dodatkowe property: package

- uruchomienie serwera **Tomcat** z idei: 

    `Run->Edit Configuration->Tomcat Server->Local-> Wskaż ścieżke do Tomcat'a -> Fix -> (war exploeded)`

- **DTO**  - używamy modelu DTO, uproszczonego modelu, aby mial w strukturze splaszczonej wystawiony uproszczony model, API powinno byc stale (po zmianie modelu)

    - Model Mapper: www: _modelmapper.org_ - konwersja automatyczna

    UWAGA: tylko raz tworzymy ModelMapper, nie tworzymy kilka razy tego obiektu, wygodnie jest stworzyc sobie fabryke (wazne aby bylo to bezpieczne dla watkow)

    - Orika - tworzymy mapper, zapisany w fabryce i korzystamy juz z obiektu z fabryki, bedzie szybszy od wszystkich innych (np.Model Mapper)

- jezeli cos trzeba dociagnac mozna dodac w konwerterach/mapperach adnotacje Transactional w metodzie

### REST API

- dobre praktyki www: **http://www.restapitutorial.com/**

- **REST Console**/ **Postman**

- wysyłanie całych obiektów (kryteriów) do pobierania: lepiej POST bo niektóre serwery mogą odrzucić, ale przez GET mamy cache'owanie wiec lepiej to sprawdzic czy dziala w realu

- konwencja zwracania obiektów w REST-API: 

    `@ResponseStatus`  

lub (zalecane podejście przez **ResponseEntity**)

    `ResponseEntity.ok(obiekt)`

- standard zwracania odpowiedzi:

    1. Wysyłam żądanie POST
    2. Zwracam w Headerze w polu Location z url do resource który zapisałem
    3. Uderzam pod zwrocony request po ten obiekt aby go pobrac

Podobno w javascript łatwiej to obsłużyć?

### **Spring Security**

    repo: 

    `https://github.com/alapierre/sample/tree/master/spring-security-acl`

    `https://github.com/alapierre/sample/tree/master/spring-rest-oauth`

- Mamy menadźera autentykacji, który łączy się z różnymi dostawcami autentykacji (LDAP, baza danych, pliki)

- Dostawcy/Providerzy: Dao(baza danych), LDAP, Remote (wywołanie serwisu), Jass

- określanie dostępności dla URLi w pliku konfiguracyjnym Springa

    `<security:http>`

- w **web.xml** włączmy obsługę security - definiuje ze wszystko ma przechodzic przez security, ustawiamy w _contextConfigLocation_ ścieżkę w classpath to pliku security(_classpath:spring-mvc-security.xml_)

- w Postman ustawiamy **BasicAuth** (login i hasło)

- reguły dla ról definiujemy na poziomie urli/http lub na poziomie usług/kontrolerów

- 2 poziomu budowania uprawnień: GRUPY i ROLE


### **Spring Boot** 

- STANDARYZACJA, KONWENCJA nad KONFIGURACJĄ

    `New->Project-->Spring Initializer`

- zawiera pluginy z wbudowaną konfiguracją, którą mozemy sami nadpisywać 

- konwencja: przejście na JavaConfig jeżeli używamy SpringBoot

- właczamy wszystko przez adnotacje w konfiguracji @Enable...

- **WebJar **- po stronie serwerowej nie dołączmy już *.js, *.html, *.css - dodajemy np. dependencje w mavenie do jquery, boostrap, itp.

- webjar jest wystawiony, nie trzeba dolaczac juz do projektu bibliotek

    `localhost:8080/webjars/jquesry/2/1/4/jquery.min.js`

- w projekcie ustawiamy Spring Boot'a jako parent - ustawia jeszcze zmienne ktore dodajac go jako dependencje musielibysmy ustawiac

Idea skróty: Ctrl + TAB

Można z poziomu Idei wygenerowac sobie plik .gitignore korzystajac z szablonow.

- REST-API: best practices - zwracamy status 204 (No Content) zamiast 200 jezeli wszystko jest OK,
podczas wysyłania operacji POST zwracamy status CREATED(201) oraz URL z linkiem do utworzonego obiektu

***

## Dzień 4 - Javascript/ AngularjS

- źródła : branch '_**javascript**_', '_**angular**_'

repo:  

    `https://github.com/landrzejewski/Szkolenie` 

    `https://github.com/landrzejewski/users-angular`

### javascript: 

- deklarujemy **każdą zmienną z użyciem 'var'**, bez tworzymy zmienne globale, ktorych unikamy (kolizje/nadpisywanie)

    `var a=5;`

- nawiasy klamrowe nie wyznaczają zasięgu zmiennej

    `function test(){`
        `b=4; // tworzymy zmienna lokalne, trzeba użyć 'var' (zmienna lokalna w zasiegu funkcji)`
    `}`

- delete user.firstname - usuwamy klucz firstname, jezeli mamy 'var' nie mozna usunac wtedy

- **deklarujemy zmienne na początku funkcji** - unikamy niespodzianej zw. z hoistingiem (undefined)

- wyrażenie funkcyjne

    `var fn = function();`

- pętla: zmienna 'i' bez 'var' jest globalna, osiagalna poza funckja

    `fun(){`
        `for(i=0; i<5;i++){`
        `}`
    `}`

- implementcja obiektów jest traktowana jak **mapa**, obiekty sa mapa, mozemy tą mape dowolnie modyfikowac (zmieniac wertosci, referencje itp.)

- dziedziczenie prototypowe - każdy obiekt ma prototyp(wzorzec), wspolny wzrorzec dla obiektów

- `for( key **in** object;)` - służy tylko do przechodzenia po kluczach obiektów, nie gwarantuje kolejności iteracji

- Idea: dodajemy nowy projekt **Static Web**

    repo: `https://github.com/landrzejewski/Szkolenie`

- typy: String, number(stalo i zmiennoprzecinkowe), boolean, undefined (bez przypisania wartosci, to nie to samo co null, ani razu nie przypisana wartosc)

- tworzymy obiekty przez literały: 

    `var t = new Array();`   -- nie jest zalecane, bo zachowuje sie inaczej w zaleznosci co do nich podamy, nie uzywamy funkcji

    uzywamy literały: []-dodawanie tabeli , {} - dodawanie obiektu


- ładowanie skryptów javascript: w `<head>` lub `<body>`, preferuje sie dodawania na koncu `<body>`

- nie zamykamy skryptu tylko używamy konwencji: 

    `<script src="test.js"></script> zamiast <script/>`

    `<script defer async>` - nie mozna używać RAZEM tych dwóch rzeczy

**'defer'** - odwlekamy wykonanie body zanim js w head sie nie wykonaja, zapewnia wywolania kolejnosci i odwleczenie wywolania skryptu do momentu kiedy body zostanie przetworzone

**'async'** - mówią ze skrypty od siebie nie zależą, skrypty moga zostać niezależnie załadowane, zapewnia pełną asynchroniczność przy ładowaniu skryptów

- **'use strict';** - przegladarka zgłasza błedy/wyjatki, jezeli są bledy, nawet na poziomie IDE(idea) zglasza jezeli sa jakies bledy

- print - referencja do funkcji, print() - wywołanie funkcji

- z idea: od razu odpalamy na serwerze aplikacji nie przez file://

- **Reactive**: mieszanka obserwatora na strumieniu zdarzeń, wszystko jest strumieniem zdarzeń, nie ma czegos takiego jak stan aplikacji tylko przycisk bedzie reagował na to co sie dzieje (zdarzenia), pozwala osiagnac abstrakcje czy wysylamy informacje synchronicznie czy asynchronicznie, czy polaczyc kilka asynchronicznych serwisów w jeden  serwis

- używamy tozsamowści **"==="**

- **THIS**

-- poza jakąkolwiek funkcją - this wskazuje na window()

-- jezeli jestesmy w funkcji ale nie ma obiektu - this wskazuje na window()


-- w funkcji obiektu: this wskazuje na ten obiekt funkcji (jeżeli funkcja zagnieżdzona w funkcji to nie jest zawsze, zalezy od przegladarki)

-- w funkcji konstruujacej - this wskazuje na tworzony obiekt


- w js obiekty sa tablicami asocjacyjnymi

- **delete **kasuje klucz a nie wartosc - jest blad, undefined tylko gdy usuniemy wartosc

- **funkcje kontruujace** - jezeli chcemy dodac wiele obiektow danego typu, wowolana z **new()** jest konstruktorem

    `function Account(number){`

        `this.number = number;`

        `this.balance = 0;`

    `}`
  
     var account1 = new Account("4444");

     
- **new()** - w pamieci tworzony jest czysty obiekt, this wskazuje na ten obiekt (zostanie na niego przypisany), automatycznie zwracany jest this (return this)

zapomnienie o new() - działamy na **window()**, mamy globalne zmienne

- jak się bronić przed brakiem new():

    `if(!(this instanceof Account)){`

        `return new Account(number);`

    `}`

- **prototype** - dodajemy wspolny klucz do obiektu prototype, wydzielamy wspolne aspekty obiekty (forma dziedziczenia, mozna przykrywac)

    `Account.prototype.deposit = function(funds)`

- **call**, **apply** - umozliwia przebindowanie funkcji, określa w ramach jakiego kontekstu uruchamiamy, zmieniamy wskazanie this'a, wykorzystywane aby this wskazywal na obiekt który wywołał zdarzenie

apply() - podajemy tablice

call() - po przecinku 

    `var config = {`
        `color: 'blue'`
    `};`

    `printColor.call(color);`

- **hermetezyzacja**: zagnieżdżanie funkcji

- w javascript jest **scope leksykalny** - liczy sie miejsce defnicji zapisu a nie miejsce wywolania(dostępu)

- kod w funkcji wykona się tylko raz: singleton przez dodanie nawiasów `(function(){...})()`

- skrypt umieszczony w `<script src= >` jest brany, to co w body jest olewane

- w funkcji konstruujacej klasy potomnej w prototypie ustawiamy prototypna instancje obiektu konstrujacego klase bazowa

- 2 sposoby dziedziczenia: 1) przez prototyp 2) przez mix'y (kopiowanie referencji do kluczy z jednego obiektu do drugiego)

- weryfikacja czy modul 'core' jest dostępny:

    `if(!core){`

        `throw new Error('Core library not found');`

    `}`

- jak używać eval(): w ten sposob ograniczamy zasieg

    `(function (){`

        `eval(...);`

    `})();`

dodatkowo mozna wyizlowac glebiej:

    `(function (){`

        `var local = 1;`

        `Function("console.log(...)"); // inny zasieg, Function jest w innym miejscu, ograniczamy zasieg `

    `})();`


### bower - dodajemy zależności

- dodajemy plik `.bowerrc` w glownym pliku projektu

- instalacja nodejs w windows

- instalacja bower

    `npm install -g bower`

- inicjalizacja bower'a

    'bower init'

- instalacja jquery, boostrap, mustache (template'y)

    `bower install jquery --save`

    `bower install bootstrap--save`

    `bower install mustache--save`


### **AngularJS**

    `bower install jquery --save`

    `bower install bootstrap --save`

    `bower install angular --save`

    `bower install angular-route --save`

- do Single Page Applications, bez przeładowania stron

- automatyczne bindowanie, podział na moduły, działa wstrzykiwanie zależności, rozdzielenie logiki od widoków, 
pozwala na rozszerzanie standardowego HTML'a (dyrektywy), 

- kontroler tylko ma wystawiac dane, serwis powinien wystawiac dane

- serwisy są singletonami, kontrolery są tworzone za każdym razem

- ładowanie dużej liczby danych z tabel: można załadować dane do LocalStorage, podmiana contentu jak w mobilnych przy scrollu

- realizacja Web Flow w aplikacji SPA(javascript/angular) - wykorzystanie LocalStorage, SessionStorage, IndexDB do zapamietywania kontekstu, zapisywania ustawien uzytkownika

- OAuth - wysyłamy post z danymi do logowania, dostajemy token z serwera, w każdym żadaniu odsyłamy go w nagłówku,
jezeli serwer uzna ze jest zły to odrzuca



***

## Dzień 5 - angularjs/ gulp / reactive programming

- repo:

    - https://github.com/landrzejewski/users-angular

    - https://github.com/landrzejewski/Reactive.git

    - https://github.com/tomekb82/ReactiveProgramming

- IDEA: mozna zainstalowac plugin aby debugowac node'a

- Instalacja Mongodb:

    `https://www.mongodb.org`

- ustawienie ścieżki w mongodb

    `mongod --dbpath "../../db"`

### cześć serwerowa 

- odpalamy serwer node dla czesci serwerowej

    `node www`

- uruchamiamy w przegladarce

    `localhost:3000`

### cześć kliencka

- odpalenie serwera dla czesci klienckiej

   `npm start`

- uruchomienie aplikacji

    `localhost:8000`

- tłumaczenia: **$translateProvider**, dane trzyma w LocalStorage, tłumaczenia przechowywane w pliku json na serwerze

- wykorzystanie tłumaczenia przez filtry

    `{{ 'user' | translate | uppercase }}`

- przez ControllerAs - tworzy namespace, zapisuje dane do konkretnego scope, nie jest on współdzielony

- kontroler: zadaniem jest przygotowanie scope, nie ma logiki biznesowej (to realizuje serwisy)

### cachowanie: 

- serwis: **$cacheFactory**

- pobieranie cache'a, mapy dla żądań http

    `$cacheFactory.get('$http')`

- przy odczycie danych z cache'e od razu rozwiązana, bo dane mamy przez

    `$q.defer().resolve(cache[settings.url]);`

- promises - na promisie robie **then()**, mozliwe wartosci: **success, fauilure, always**

    `service.get(...).then(function(response){...});`




### dyrektywy

- zalecane: element(E), atrybut(A)

- funkcja link odpalana jest raz

- na elemencie mozemy modyfikowac zachowanie elementu przez jquery

- przykład dyrektywy do rysowania wykresu

- **scope**: 

    `ustawiony na true - tworzy niezalezny scope, nie mozna korzystac`

    `izolowany - izolowana komunikacja z scope'ami nadrzednymi`

      `'=' - chce dostac sie do parametrow scope'a, sięga do SCOPE`

      `'@' - dostajemy sie do atrybutu, sięga do ATRYBUTU`

- do rysowania wykresów używamy jquery (**$.plot**)


- offline working: **Application Cache**(_depracated_) wrzucał cały content to cache (w manifescie definiujemy co chcemy cachowac, to przegladarka cacheuje i korzysta z tej wersji co w manifescie): **Service Worker** mają przejąć to role, ale nie wszystkie przegladarki to wspieraja (opieraja sie o promisy)

### Meteor

- framework SPA, integruje mongodb, node, sockety, mozna strone frontendowa tworzyc w AngularJS

### GULP

- instalacja gulp'a

    `npm install -g gulp`

- dodajemy jeszcze package.json

    `npm init`

    `npm install --save_dev gulp`

    `npm install --save_dev gulp-concat`  //konkatencja/łączenie plików

    `npm install --save_dev gulp-uglify`  //zaciemnianie i minifikacja kodu

    `npm install --save_dev gulp-webserver`  //uruchomienie serwera

- definiowanie zadań w gulpfile.js

- dużo 

### reactive programming

- www: **`http://reactivex.io/languages.html`**

- mogę generować wiele zdarzen jednoczesnie i je obserwowac

- przez promisy mamy sekwencyjne pobieranie (przez zagniezdzanie), przez reactive mamy zrównoleglenie operacji/ jednocześnie, asynchronicznie z wielu zdarzeń, które później są zbierane,scalane

- mozemy reagowac na wiele zdarzen

- wszystko traktujemy na strumień, na strumień mozemy nakładać funkcje (filtry, map), strumien płynie dalej, możemy po drodze zmieniać działanie przez wprowadzenie tych funkcji modyfikujacych strumien

- na tych strumieniach mozna zakładać obserwatorow (połączenie promise'a z obserwatorem)

- obiekt moze generowac strumien dowolnie dlugo, zdarzen moze byc nieskonczenie wiele, strumien jest nieskonczony w odroznieniu do promisy(bedacej jednorozowa), strumien jest nieskonczony

- funkcja merge() moze scalic nam strumienie

- mozna zakladac wiele obserwatorow na jednym strumieniu

- umozliwia synchronizacje danych z roznych serwerow

- izoluje klienta od synchronicznosci/asynchronicznosci serwera

- jezeli mamy duzo requestow mozna przez Reactive konsolidowac wykonywanie danych w jeden strumien i na nim operujemy

- **just()** - tworzymy strumien i od razu zapychamy danymi

- **create()** - tworzy strumien, które pojawia sie na onNext()

#### - implementacja

- tworzenie strumienia (w js):

    `var requestStream = Rx.Observable.just('https://api.github.com/users');`

- dodajemy obserwatora na strumieniu

- obserwator będzie wołał request przez jquery

- przyklad mapowania (recznego jednego strumienia w drugi): 2 strumienie 2 obserwatorow

    `var requestStream = Rx.Observable.just('https://api.github.com/users');`

    `requestStream.subscribe(function(requestUrl){`

    `var responseStrem = Rx.Observable.create(function(observer){`

        `$.getJSON(requestUrl)`
            `.done(function(response){`
                `observer.onNext(response);`
            `})`
            `.fail(function(xhr, status, error){`
                `observer.onError(error);`
            `})`
            `.always(function(){`
                `observer.onCompleted(); // zamykamy strumien`
            `});`
    `});`
    `responseStrem.subscribe(function(response){`
        `console.log(response);`
    `})`

    `});`


- lepiej do zmapowac, dostajemy strumien strumieni, a chcemy zwracac dane wiec musimy splaszyc mape (flatMap),
1 obserwator, 1 strumien przechodzi w 2 strumien

    `var requestStream = Rx.Observable.just('https://api.github.com/users');`

    `var responseStrem = requestStream.flatMap(function(url){`
        `return Rx.Observable.fromPromise($.getJSON(url));`
    `});`

    `responseStrem.subscribe(function(reposne){`
        `console.log(response);`
    `});`


- podpinamy strumien pod klikniecie guzika

    `var refreshButton = document.querySelector('.refresh');`


    `//strumien ze ktos kliknal przycisk`

    `var refreshClickStream = Rx.Observable.fromEvent(refreshButton, 'click');  `


    `// konwersja 2 strumienia w drugi, dodatkowo dawa poczatkowa wartosc przez startWith`

    `//mapujemy/zamieniamy na randomowy adres URL, tym  strumieniem dajmey randomowy url`

    `var requestStream = refreshClickStream.map(function () {    `

    `var randomOffset = Math.floor(Math.random() * 500);`

    `return 'https://api.github.com/users?since=' + randomOffset;`

    `}).startWith('https://api.github.com/users');`


    `// mapujemy na 3 strumien, konieczne mapowanie bo dostajemy strumien z API`

    `var responseStream = requestStream.flatMap(function(url){`

        `return Rx.Observable.fromPromise($.getJSON(url));`

    `});`

    `responseStream.subscribe(function(response){`

        `console.log(reponse);`

    `});`


### XA datasource

- realizacja transakcji rozproszonych

- _1 transakcja_ i mamy _2 rozne enity manager_ to wstrzykujac je mamy obsluge rozproszonych pod warunkiem ze nasz dostawca obsluguje XA JTA; mamy 1 Transaction managera ale rozne enity managery zgodnosc z JTA XA wystarczy, każdy EM ma dostęp do różnych baz danych, Data Source trzeba skonfugurowac jako XA, jezeli cos nie tak z obydwu baz tranaskcje są wycofywane

? czy na dwóch Transaction managerach to zadziała - do sprawdzenia ???

- serwer **Atomikos** - serwer dedykowany do transakcji JTA, koorrdynuje czy wszystko poszlo ok na wszystkich bazach danych czy nie, ten serwer to koordynuje

- jezeli potrzebujemy współpracy w wieloma bazami danych

- musimy miec zgodność z Java Transaction API

- definiujemy XA datasource

### Zdarzenia w AngularJS

- przesyłanie wiadomości miedzy scopeami

    emit() - emituje do gory
    broadcast()  -emituje w dol

- Zdarzenia - obsługa zdarzeń na zasadzie obserwatora

- on() - typ zdarzenia na ktorym nasluchujemy

    root() -> broadcast() - moze poinformowac rozne kontrolery o jakims zdarzenia, na kazdym scopie tego kontrolera trzeba ustawic on() na nasluchuwanie

    kontroller() ->emit() - powiadamia root scopy o czyms, a ten z kolei np.pozostale kontrolery

### OAuth

- url do serwera: **oauth/token**

- parametry requesta uwierzytelniajacego

    - grant_type: password

    - client_id: identyfiaktor aplikacji

    - username

    - password


- dostaje w odpowiedzi nastepujace parametry

    - access_token
 
    - token_type

    - refresh_token


- jezeli chcemy zmienic token - wysylamy **refresh_token** w żadaniu

- przy kazdym requescie ustawiamy **HEADER**

    - token ustawiamy w headerze, nie ciasteczkach - jest dzieki temu bezpieczniejsze

    - pod kluczem Authorization ustawiamy wartosc: <typ tokena> <access_token>

- **Spring Security** - zawiera moduł do **OAuth**, tokeny są przechowywane w bazie danych lub roznych miejscach,
my tylko konfigurujemy, Spring zalatwia wszystko za znas

- po stronie klienta wysyłamy tylko żądania

### Swagger

- narzedzie czytajace dokumentacje API-REST'owego, pokazuje metody, przykladowe requesty, mozna rowniez testowa

- automat robi to na podstawie adnotacji - generuje dokumentacje API-restowego


### JavaConfig

- konfiguracja **DispatcherServlet**

- jezeli kilka **ViewResolverow **- ustawiamy Order (koljnosc ladowania)

- **messageSource()** - musi sie tak nazywac (!), nie mozna tego zmienic

- @Import - mozna importowc rozne pliki konfiguracyjne, zbiera kilka w jeden (mozna tez innym sposobem przez WebCongigInitializer)

- Security: 

    - ustawiamy providera na jdbc/ldap,

    - **login()**: uwaga na zapetlenie formularza logowania, trzeba dac permitAll()

    - configure(): na poziomie metod i http


### Bezstanowe systemy

- są lepsze niż stanowe-> problemy ze skalowalnością(klastrowanie)

- uwaga na cache'owanie


    `landrzejewski@sages.com.pl`


-----------------------------
- pełny przykład 

`var refreshButton = document.querySelector('.refresh');`

`var closeButton1 = document.querySelector('.close1');`

`var closeButton2 = document.querySelector('.close2');`

`var closeButton3 = document.querySelector('.close3');`

`var refreshClickStream = Rx.Observable.fromEvent(refreshButton, 'click');`

`var close1ClickStream = Rx.Observable.fromEvent(closeButton1, 'click');`

`var close2ClickStream = Rx.Observable.fromEvent(closeButton2, 'click');`

`var close3ClickStream = Rx.Observable.fromEvent(closeButton3, 'click');`

`// Trigger, pierwszy event do odpalenia, zwracamy href z uzytkownikami`

`var requestStream = refreshClickStream.startWith('startup click')`

    `.map(function () {`

        `var randomOffset = Math.floor(Math.random() * 500);`

        `return 'https://api.github.com/users?access_token=3eade25186fb8faf791ed6cf47640b559b68cb56&since=' + randomOffset;`

    `});`

`// mapowanie na strumien requestow, zwracane dane z serwera i zapisywane w wyjsciowym strumieniu`

`var responseStream = requestStream`

    `.flatMap(function (requestUrl) {`

        `return Rx.Observable.fromPromise($.getJSON(requestUrl));`

    `});`

`// funkcja pomocnicza - utworzenie strumienia sugestii`

`// tworzymy nowy strumien`

`function createSuggestionStream(closeClickStream) {`

    `return closeClickStream.startWith('startup click')`

        `.combineLatest(responseStream,`

            `function (click, listUsers) {`

                `return listUsers[Math.floor(Math.random() * listUsers.length)];`

            `}`

        `)`

        `.merge(refreshClickStream.map(function () {`

                `return null;`

            `})`

        `)`

        `.startWith(null);`

`}`

`// strumienie sugestii`

`var suggestion1Stream = createSuggestionStream(close1ClickStream);`

`var suggestion2Stream = createSuggestionStream(close2ClickStream);`

`var suggestion3Stream = createSuggestionStream(close3ClickStream);`


`// Rendering ---------------------------------------------------`

`function renderSuggestion(suggestedUser, selector) {`

    `var suggestionEl = document.querySelector(selector);`

    `if (suggestedUser === null) {`

        `suggestionEl.style.visibility = 'hidden';`

    `} else {`

        `suggestionEl.style.visibility = 'visible';`

        `var usernameEl = suggestionEl.querySelector('.username');`

        `usernameEl.href = suggestedUser.html_url;`

        `usernameEl.textContent = suggestedUser.login;`

        `var imgEl = suggestionEl.querySelector('img');`

        `imgEl.src = "";`

        `imgEl.src = suggestedUser.avatar_url;`

    `}`

`}`

`suggestion1Stream.subscribe(function (suggestedUser) {`

    `renderSuggestion(suggestedUser, '.suggestion1');`

`});`

`suggestion2Stream.subscribe(function (suggestedUser) {`

    `renderSuggestion(suggestedUser, '.suggestion2');`

`});`

`suggestion3Stream.subscribe(function (suggestedUser) {`

    `renderSuggestion(suggestedUser, '.suggestion3');`

`});`








