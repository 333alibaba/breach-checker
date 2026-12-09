stan Podów backendu w trakcie pierwszej próby (wynik get pods z nowym Podem w CrashLoopBackOff i starymi w Running:

NAME                       READY   STATUS              RESTARTS        AGE
backend-68c4f7bd6f-rhkz4   0/1     ContainerCreating   0               1s
backend-778c4994dd-bvhxm   1/1     Running             2 (6m32s ago)   6m36s
backend-778c4994dd-zgwgc   1/1     Running             2 (6m32s ago)   6m36s

 linia z błędem z logs --previous:

 FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']

wyniki pięciu poleceń exec:

tolka@fedora ~/metody_wir/breach-checker $kubectl exec deploy/backend -- id
uid=999(appuser) gid=999(appuser) groups=999(appuser)

tolka@fedora ~/metody_wir/breach-checker $kubectl exec deploy/backend -- touch /etc/test
touch: cannot touch '/etc/test': Read-only file system
command terminated with exit code 1

tolka@fedora ~/metody_wir/breach-checker $kubectl exec deploy/backend -- touch /tmp/test

tolka@fedora ~/metody_wir/breach-checker $kubectl exec deploy/backend -- grep CapEff /proc/1/status
CapEff:	0000000000000000

tolka@fedora ~/metody_wir/breach-checker $kubectl exec deploy/log -- touch /app/test
touch: cannot touch '/app/test': Read-only file system
command terminated with exit code 1

============

docker-compose.yml -> k8s/*.yaml
read_only: true -> securityContext.readOnlyRootFilesystem: true
security_opt: [no-new-privileges:true] -> securityContext.allowPrivilegeEscalation: false
cap_drop: [ALL] -> securityContext.capabilities.drop: ["ALL"]
tmpfs: [/tmp] -> volumeMounts (/tmp) i volumes.emptyDir (medium: Memory)

=======

Stare Pody pozostają w stanie Running i nadal przyjmują ruch z backendu, dopóki nowe pody sie nie uruchomią poprawnie i nie osiągną statusu Ready

szesnastkowa maska bitowa pokazujaca, jakie uprawnienia jądra są w danej chwili aktywne dla głównego procesu w kontenerze, same zera mowia ze proces nie ma zadnych dodatkowych przywilejow na poziomie jądra systemu

2. 

wyniki wszystkich curl, INSERT, DEL i count(*):

{"found":false}
=====
INSERT 0 1
1
{"found":true}
====
{"found":true}
 count 
-------
    89
[pod/backend-57c4dd799d-562z6/backend] check: hash=bc454... cache=miss
[pod/backend-57c4dd799d-562z6/backend] check: hash=bc454... cache=hit
[pod/backend-57c4dd799d-k45xp/backend] check: hash=bc454... cache=miss

====
1
{"found":false}
[pod/backend-57c4dd799d-562z6/backend] check: hash=bc454... cache=miss
[pod/backend-57c4dd799d-562z6/backend] check: hash=bc454... cache=hit
[pod/backend-57c4dd799d-562z6/backend] check: hash=bc454... cache=miss
[pod/backend-57c4dd799d-k45xp/backend] check: hash=bc454... cache=miss

backend nadal odpowiadał true, ponieważ odczytywał wynik zapisany wcześniej w osobnym Podzie redis

dane dopisane poleceniem INSERT przepadły, ponieważ w manifeście bazy katalog danych postgres był zamontowany jako wolumen emptyDir, który jest powiązany z konkretnym podem

nowy pod wystartował z pustym katalogiem, więc skrypt startowy zainicjalizował bazę i wczytał 89 rekordów od nowa

w docker compose wolumen nazwany pgdata istnieje niezależnie od kontenerów,wiec po docker compose down i up dodane dane przetrwalyby restart

3.

wynik nslookup backend:

Server:		10.96.0.10
Address:	10.96.0.10:53

Name:	backend.default.svc.cluster.local
Address: 10.108.85.44

linie logów z nazwami trzech różnych Podów i stan podow po apply:

[pod/backend-57c4dd799d-562z6/backend] check: hash=7c4a8... cache=hit
[pod/backend-57c4dd799d-brfxv/backend] W bazie jest 89 hashy
[pod/backend-57c4dd799d-k45xp/backend] check: hash=7c4a8... cache=hit


NAME                       READY   STATUS        RESTARTS   AGE
backend-57c4dd799d-562z6   1/1     Running       0          22m
backend-57c4dd799d-brfxv   1/1     Terminating   0          38s
backend-57c4dd799d-k45xp   1/1     Running       0          22m

wynik curl z czasem przy zatrzymanym log:
{"found":true}
 czas: 0.031268s

 nslookup backend zwraca tylko jeden adres ip, a w docker compose przy --scale backend=3 wbudowany serwer DNS zwracał wszystkie trzy adresy poszczególnych kontenerów

 nazwa backend prowadzi do service backend z jednym stalym adresem ip, do ktorego niezmiennie odnosil sie frontend

 apply zmniejszylo liczbe podow, poniewaz zrodlem prawdy jest manifest yaml, gdzie istnieje zapis replicas:2

 obiekt service log nadal istnial, a z nim jego wspis w dns. gdy backend od razu probowal sie polaczyc ale zaden pod nie nasluchiwl, polaczenie zostalo zerwane


