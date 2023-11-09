# Video Database 
## 1st Project - Object-Oriented Programming Course 
###  Barbu Maria-Alexandra, 325CD
[mariabarbu27@yahoo.com](mailto:mariabarbu27@yahoo.com)

## Table of Contents
1. [Project Overview](#Project-Overview)
2. [Implementation Issues](#Implementation-Issues)

      2.1 [Modified Java Classes](#Modified-Java-Classes)

      2.2 [New Implemented Classes](#new-Implemented-Classes)

3. [Testing](#Testing)

> Success is the sum of small efforts, repeated day in and day out. — Robert Collier 

## Project Overview
This is a **Java** project that implements an **_online database_** of information related to viewed and rated films/tv-shows where users can receive recommendations based on their preferences ([IMDb](https://www.imdb.com/)-like platform).

Detailed architecture and general flow information can be found here: [VideoDatabse](https://ocw.cs.pub.ro/courses/poo-ca-cd/arhiva/teme/2020/tema).

## Implementation Issues
### Modified Java Classes

Am facut urmatoarele adaugiri in clasele din schelet:

| **Clasa creată** | **Descrierea conținutului relevant** |
 --- | ---
| **Season** | _**Double average_ratings**_ = media aritmetica a ratingurilor unui sezon |
| **ActorInputData** | _**public Double media_ratingurilor**_ = media ratingurilor videourilor in care actorul respectiv a jucat<br><br>_**private Integer number_of_awards**_ (cu getter si setter) = numarul total de premii ale unui actor<br><br>_**public int compareTo(ActorInputData o)**_ = functie care compara doi actori dupa criteriile _media ratingurilor_ si _ordinea alfabetica a numelor_ in aceasta ordine<br><br>_**public static Comparator<ActorInputData> AwardsComparator**_ = un obiect de tip _Comparator_, de fapt o clasa interna anonima care contine metoda _compare_ ce compara doi actori dupa criteriile _number of awards_ si _ordinea alfabetica a numelor_, in aceasta ordine<br><br>_**public static Comparator<ActorInputData> NameComparator**_ = un obiect de tip _Comparator_, contine metoda _compare_ ce compara doi actori in functie de ordinea alfabetica a numelor |
| **MovieInputData** | _**public Double average_rating**_ = media tuturor ratingurilor unui film<br><br>_**private Integer numar_voturi**_ (plus getter si setter) = numarul total de liste de _favorite_ in care un film se gaseste<br><br>_**private Integer numar_vizualizari**_ (plus getter si setter) = numarul total de vizualizari ale unui film<br><br>_**public static Comparator<MovieInputData> RatingsComparator**_ = obiect de tip _Comparator_ care incapsuleaza metoda _compare_ ce compara doua filme dupa criteriile _average rating_ si _ordinea alfabetica a titlurilor_, in aceasta ordine<br><br>_**public static Comparator<MovieInputData> FavoriteComparator**_ = obiect de tip _Comparator_ care incapsuleaza metoda _compare_ ce compara doua filme dupa criteriile _numar de voturi_ si _ordinea alfabetica a titlurilor_, in aceasta ordine<br><br>_**public static Comparator<MovieInputData> DurationComparator**_ = obiect de tip _Comparator_ care incapsuleaza metoda _compare_ ce compara doua filme dupa criteriile _durata_ si _ordinea alfabetica a titlurilor_, in aceasta ordine<br><br>_**public static Comparator<MovieInputData> NumberViewsComparator**_ = obiect de tip _Comparator_ care incapsuleaza metoda _compare_ ce compara doua filme dupa criteriile _numar total de vizualizari_ si _ordinea alfabetica a titlurilor_, in aceasta ordine |
| **SerialInputData** | _**public Double rating**_ = ratingul mediu al unui serial<br><br>_**private Integer numar_voturi**_ (plus getter si setter) = numarul de aparitii ale serialului in listele de _favorite_ ale utilizatorilor<br><br>_**private Integer duration**_ (plus getter si setter) = durata totala a unui serial<br><br>**_private Integer nr_views_** (plus getter si setter) = numarul total de vizualizari ale serialului respectiv<br><br>_**public static Comparator<SerialInputData> RatingsComparator**_ - contine metoda _compare_ care compara doua seriale dupa criteriile _rating_ si _ordinea alfabetica a titlurilor_, in aceasta ordine<br><br>_**public static Comparator<SerialInputData> FavoriteComparator**_ - contine metoda _compare_ care compara doua seriale dupa criteriile _numar de voturi_ si _ordinea alfabetica a titlurilor_, in aceasta ordine<br><br>_**public static Comparator<SerialInputData> DurationComparator**_ - contine metoda _compare_ care compara doua seriale dupa criteriile _durata_ si _ordinea alfabetica a titlurilor_, in aceasta ordine<br><br>**_public static Comparator<SerialInputData> NrViewsComparator_** - contine metoda _compare_ care compara doua seriale dupa criteriile _numar vizualizari_ si _ordinea alfabetica a titlurilor_, in aceasta ordine |
| **ShowInput** | _**private Double ratingg**_ (plus getter si setter) = rating-ul mediu al unui video<br><br>_**public static Comparator<ShowInput> RatinggComparator**_ - contine metoda _compare_ care compara doua videouri dupa criteriile _rating_ si _ordinea alfabetica a titlurilor_, in aceasta ordine |
| **UserInputData** | **_public ArrayList<Integer> number_of_ratings_movies_** (plus getter si setter) = un ArrayList initializat cu valori nule care contine _1_ pe pozitia _i_ daca al _i_-lea film din lista de filme a primit rating de la userul respectiv<br><br>**_public ArrayList<ArrayList<Integer>> number_of_ratings_seriale_** (plus getter si setter) = un ArrayList de ArrayList-uri initializat cu valori nule care contine _1_ pe randul _i_ si coloana _j_ daca al _i_-lea serial din lista de seriale a primit rating pentru sezonul _j_<br><br>_**private Integer nr_total_ratinguri_date**_ (plus getter si setter) = numarul de ratinguri date pentru filme si seriale de catre userul respectiv<br><br>_**public static Comparator<UserInputData> NumberRatingsComparator**_ = contine metoda _compare_ ce compara doi useri dupa criteriile _numar total de ratinguri date_ si _ordinea alfabetica a username-ului_, in aceasta ordine |

### New Implemented Classes

Am implementat urmatoarele noi clase:

| **Numele clasei Java** | **Descrierea metodei relevante** |
 --- | ---
| **CommandFavorite** | metoda _**comandafavorite**_ - gaseste in lista de utilizatori din input utilizatorul care da comanda, apoi parcurge lista sa de videouri vizualizate; daca videoul din parametrii comenzii a fost vizualizat si nu apare in lista de _favorite_, realizeaza inserarea sa |
| **CommandView** | metoda _**comanda_vizualizare**_ - incrementeaza numarul de vizualizari ale unui video |
| **CommandRating** | metoda _**comanda_rating**_ - adauga rating unui film/sezon vizualizat, actualizeaza campurile de _number_of_ratings_movies_ si _number_of_ratings_seriale_ ale userului |
| **QueryAverage** | metoda **_cautare_medie_ratinguri_** - seteaza campurile _rating_ (la seriale), _average_ratings_ la sezoane, _average_rating_ la filme si _media_ratingurilor_ la actori; realizeaza sortarea prin intermediul Comparatorului |
| **QueryAwards** | metoda _**cautare_premii**_ - calculeaza numarul total de premii ale unui actor, cauta in lista sa de premii acele premii specificate in comanda, seteaza campul _number_of_awards_, foloseste _Comparator_ pentru a realiza sortarea ceruta |
| **QueryFilterDescription** | metoda _**cautare_cuvinte_cheie**_ - cauta in descrierea actorului cuvintele cheie din comanda, le adauga pe cele gasite intr-o lista, elimina duplicatele din lista prin intermediul clasei _HashSet_; daca lista contine exact atatea cuvinte cate sunt in filtrul comenzii, adaug actorul intr-o lista de actori cautati, pe care in final o sortez folosind un _Comparator_; am folosit metoda _split_ pentru a parcurge cuvant cu cuvant descrierea fiecarui actor |
| **QueryVideosRating** | metoda _**cauta_videouri_rating**_ - mai intai seteaza rating-ul mediu pentru fiecare video (exact ca in metoda din _QueryAverage_), apoi parcurge lista de filme/seriale si le adauga intr-o lista pe cele care au anul si genul din comanda; am considerat si cazurile in care ambele filtre sunt nule (sau cel putin unul dintre ele); in final, metoda sorteaza filmele/ serialele folosind un _Comparator_ |
| **QueryVideosFavorite** | metoda _**cauta_videouri_favorite**_ - parcurge lista de filme/seriale, apoi parcurge toate listele de _favorite_ si numara aparitiile unui video prin liste; seteaza campul _numar de voturi_ atat pentru filme, cat si pentru seriale; adaug intr-o lista toate filmele/ serialele care au toate genurile si anul din comanda (din nou, cazuri pentru filtre nule) si sortez lista prin intermediul _Comparatorului_ dupa cele doua criterii din enunt |
| **QueryVideosLongest** | metoda **_cauta_videouri_durata_** - seteaza campul de _durata_ al fiecarui serial si, exact ca la metodele precedente, adauga intr-o lista toate filmele/serialele care respecta cele doua filtre (an si genuri); in final, sortare |
| **QueryVideosMostViewed** | metoda _**cauta_videouri_vizualizari**_ - seteaza numarul total de vizualizari al fiecarui film/serial, adauga intr-o lista filmele/ serialele care au anul si genurile din filtre, in final realizeaza o sortare avand ca prim criteriu numarul de vizualizari |
| **QueryUsersRatings** | metoda **_cauta_users_** - seteaza campul _nr_total_ratinguri_date_ al fiecarui user si realizeaza o sortare a utilizatorilor in functie de numarul de ratinguri date |
| **RecommendationStandard** | metoda **_recomanda_primul_nevazut_** - parcurge lista de filme, apoi pe cea de seriale din baza de date pana cand gaseste un video nevizualizat |
| **RecommendationBestUnseen** | metoda _**recomanda_best_unseen**_ - formeaza o lista cu toate videourile nevizualizate de userul din comanda, seteaza campul de _rating_ din clasa _ShowInput_, calculeaza cel mai bun rating si intoarce primul video din baza de date care are ratingul egal cu cel calculat |
| **RecommendationPopular** | metoda _**recomanda_popular**_ - seteaza numarul de vizualizari ale fiecarui film/serial, apoi calculeaza numarul de vizualizari pentru fiecare gen in parte si introduce aceste informatii intr-un _Map_ de tipul _(gen, nr. vizualizari)_; adauga si intr-o lista numarul de vizualizari pt. fiecare gen, iar prin intermediul acesteia construieste o alta lista cu toate genurile de videouri, de la cel mai popular gen in jos; realizeaza o lista cu toate videourile nevizualizate de userul din parametrii actiunii, apoi cauta primul video nevizualizat din cel mai popular gen (daca exista, daca nu, trece la urmatorul gen din lista samd) |
| **RecommendationFavorite** | metoda **_recomanda_favorite_** - construieste o lista cu toate videourile nevizualizate de userul din parametrii actiunii, apoi o lista cu numarul de aparitii in listele de _favorite_ ale fiecarui video dintre cele nevizualizate, sorteaza lista si apoi gaseste primul video din baza de date care are acel numar maxim de voturi calculat anterior |
| **RecommendationSearch** | metoda **_recomanda_gen_** - construieste o lista cu toate videourile nevizualizate de userul din comanda, apoi o alta lista cu toate videourile nevizualizate din genul cerut, in final sorteaza lista dupa rating |

In clasa Main am parcurs lista de comenzi din input, si, in functie de parametrii actiunii respective, am apelat functia corespunzatoare dintr-una din clasele create si mentionate mai sus. 

Mesajul intors de fiecare actiune a fost adaugat in _arrayResult_ prin intermediul functiei _writeFile_.

## Testing

The **_Main_** class runs the checker on your implementation.

Run _**Main**_ to test your implementation from the _IDE_ or from _command line_.

Run the _main_ method from _**Test**_ class with the name of the input file from the command line and the result will be written to the _**out.txt**_ file. Thus, you can compare this result with _**ref**_.

![image](https://static.amazon.jobs/teams/53/thumbnails/IMDb_Jobs_Header_Mobile.jpg?1501027253)
