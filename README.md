## Zadatak 15:
<p>docker pull postgres:15.6</p>

## Zadatak 16:
<p>  docker run --name moj_kontejner -e POSTGRES_PASSWORD=sifra -d postgres 
(ja sam ga nazvao moj_kontejner kako bih isporbao, posle sam promenio na baza) </p>

## Zadatak 17:
<p> docker run --name baza -e POSTGRES_PASSWORD = sifra ` -v "C:\Users\Dusan\Desktop\wp\vezbe\vezba_2\202526_OAS_GI_VP_V2_LUKOVIC_DUSAN\data</p>

## Zadatak 18:
<p>docker exec -it baza psql -U postgres -c "CREATE USER app WITH PASSWORD 'app123';"</p>

## Zadatak 19:
<p>Kontejner ne moze da se obrise, dok radi. Mora se prvo zaustaviti, pa obrisati. </p>
<p>docker container stop baza</p>
<p>docker container rm baza</p>

## Zadatak 20:
<p><p> docker run --name baza_1 -e POSTGRES_PASSWORD = sifra ` -v "C:\Users\Dusan\Desktop\wp\vezbe\vezba_2\202526_OAS_GI_VP_V2_LUKOVIC_DUSAN\data\init.sql</p>
<p>ja sam ovaj kontejner nazvao baza_1, kako bi se on razlikovao od ostalih</p>

## Zadatak 21:
<p>docker exec -it baza_1 psql -U postgres</p>
<p>postgres=# CREATE USER app WITH PASSWORD 'app123';
CREATE ROLE
postgres=# GRANT ALL PRIVILEGES ON DATABASE app TO app;
GRANT</p>

## Zadatak 22:
<p>build -t postgres_init . docker run -d --name baza_1 -e POSTGRES_PASSWORD=sifra </p>
<p>ovde sam nazvao kontejner baza_1 bi se razlikovao</p>
<p>postgres_init docker exec -it baza_1  psql -U app -d app </p>


