Szkolenie Spring

# Dzień 1

- repo: 

https://github.com/alapierre

https://github.com/alapierre/asseco_2015_12_14

- należy używać Springowego REST zamiast Jersey, bo jest pełne wsparcie

- OAuth - narzędzia do zabezpieczania (security) z wykorzystaniem tokenów, dane użytkownika trzymamy w tokenie, dane mozemy cache'owac

- Terrakota - umożliwia klastrowanie JVM'ów, odpalanie wątków na różnych na róznych maszynach, ale traktujemy jako jeden JVM
 
- Apache Hadoop - dobra integracja ze Spring

- WebFlow - modelowanie np. zgłaszenie szkody, brak persystencji, modelowanie flow dla jednego usera, ktory przechodzi cały flow od poczatku do konca

- jBPM - dla systemów WorkFlow, alternatywa dla WebFlow, dane są persystowane, różne role, różny czas wykonania

- usługi: contract first(zaczynamy od xmli, lepsze podejscie), service first

- Spring Batch: przetwarzanie danych w trybie wsadowym (ETL), inicjalizowanie danych jakimis danymi z 1 do 2 systemu, dane wyciagane z bazy danych lub pliku (txt, xml),
możliwość zrównloleglenia na kilka watków, wiele konektorów (excel,xml, txt)

- Spring Integration - umożliwia uproszczone wsparcie, lepiej używać Camel'a

- Spring Worflow - do rozbudowy, Activity lepiej używać

- odchodzi się od obiektów sesyjnych - jest problem z klastrowaniem, replikacją sesji, teraz replikacja sesji to nie jest problem

- profilowanie, wczesniej przez konfigurcyjne descryptory w xml, ale np. zapis propertiesów w bazie danych, zapisywane w sesji podczas logowania uzytkownika, przeładowywane automatycznie, bez restartu aplikacji

- projekt: mamy master pom.xml oraz podrzędne

- SVN vs GIT: w gicie mamy kopie repozytorium, lokalna kopia repozytorium, zaletą gita jest szybkie przełaczanie miedzy branch'ami

- git stach/unstach - schowek w git

- adnotacja component scan automatycznie dodaje annottion-config

- dodawanie placeholderow:

`<context:property-placeholder location="system.properties"/>`

 `@Value("${city}")`

 `private String city;`

- preferowane dodawanie adnotacji @Autowired w seeterach a nie konstruktorach, bo za dużo zmiennych dodajemy

- dodawanie kolejnych plikow konfiguracyjnych xml w kontekscie przez:

` <import resource="" />`

- dodawanie obiektów specjalnych: implementacja BeanPostProcessor() (metody postProcessBeforeInitialization()/postProcessAfterInitialization mają zwracać Object bo inaczej nie dodamy do kontekstu springa)

- jvisualvm - narzedzie do monitorowania JVM - minitorowanie CPU, stos, dodawanie MBeanów - trzeba dodać Plugin

- zamykanie kontekstu springa: AbstractApplicationContext, context.registerShutdownHook();

- można ustawic w konfiguracji xml jak ma się nazwywaćdomyslna nazwa metody init/destroy - per cały kontekst srpinga/ lub per bean

- konwertery (edytory): extendts PropertyEditorSupport (setAsText(), setValue())

- @Value bierze jako pierwsze, olewa/nadpisuje wartosci z xml/adnotacji


# Dzień 2

- python: 

http://workshop-python.readthedocs.org/en/latest/

http://www.infoq.com/presentations/dynamic-static-typing






