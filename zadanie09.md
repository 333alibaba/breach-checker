1. 
linie z log_attempts_total z wyniku wget :

# HELP log_attempts_total Liczba zarejestrowanych prob sprawdzenia hasla
# TYPE log_attempts_total counter
log_attempts_total{found="true"} 1.0
log_attempts_total{found="false"} 5.0

wartości dla found="true" i found="false" odczytane z panelu w Grafanie:

false = 5 true =1 

endpoint /metrics nie wymaga uwierzytelniania, więc udostępnianie w nim początków skrótów zdradzałoby informacje o tym, jakie hasła sprawdzamy

Po wykonaniu docker compose up -d --build log wartości licznika zerują się, bo licznik Counter z biblioteki prometheus-client przechowuje swój stan wyłącznie w pamięci ram procesu Pythona

2. 

odnośnik do zielonego uruchomienia workflow z jobem build-log:
https://github.com/333alibaba/breach-checker/actions/runs/48361644167

wynik kroku Usługa log zapisała próbę skopiowany z logu joba verify:

Run docker compose logs log | grep "'hash_prefix': '7c4a8'"      
time="2026-12-09T17:28:02Z" level=warning msg="The \"GRAFANA_PASSWORD\" variable is not set. Defaulting to a blank string."
log-1  | log: {'time': '2026-12-09T17:28:02+00:00', 'hash_prefix': '7c4a8', 'found': True}

Test dymny sprawdza logi usługi log, ponieważ komunikacja backendu z usługą log jest odizolowana

3. 

wszystkie curl:

{
  "found": false
}
 czas: 0.042337s

==========
INSERT 0 1
{
  "found": false
}
 czas: 0.012633s

========

(integer) 267
(integer) 1
{
  "found": true
}
 czas: 0.022194s

==========

{
  "found": true
}
 czas: 7.798642s

logi z abckendu:
backend-1  | check: hash=bc454... cache=hit
backend-1  | check: hash=bc454... cache=miss
backend-1  | check: hash=bc454... cache=niedostępny


Backend odpowiadał false mimo dodania skrótu do bazy, ponieważ w pamięci Redisa znajdował się jeszcze ważny wpis z poprzedniego zapytania z czasem życia TTL = 300s, więc aplikacja odczytywała nieaktualny wynik

naprawa:  unieważnienie, usuwając przez DEL dany klucz w Redisie w momencie dopisania skrótu do bazy albo skracając czas TTL

Gdyby w funkcji find_cached zabrakło obsługi wyjątku except redis.RedisError, zatrzymanie kontenera redis wywołałoby nieobsłużony błąd połączenia i zwróciło użytkownikowi błąd 500