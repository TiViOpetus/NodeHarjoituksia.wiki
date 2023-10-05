# Viimeinen esimerkki

Seuraavassa esimerkissä on liitosehtoja, alikyselyitä ja koostefunktio ehtona. Kysely on totetutettu SQLite-tietokannassa, jossa ei voi käyttää kaikkia joukko-opillisia operaatioita. 

```sql
-- Haetaan person-taulusta nimitiedot ja vuositulot income-taulusta
SELECT name AS tilaaja, annual_income AS tulot

-- Määritellään sisäliitos taulujen välille henkilötunnuksen perusteella
FROM person INNER JOIN income ON person.ssn = income.ssn

-- Haetaan henkilö-ID alikyselyllä facebook-tapahtumataulusta
WHERE person.id IN (
SELECT person_id FROM facebook_event_checkin

-- Käytetään ehtona drivers_license-taulusta saatavaa henkilö-ID-numeroa
WHERE person_id IN (
	SELECT person.id
        
        -- Määritellään taulujen välinen sisäliitos
	FROM drivers_license INNER JOIN person ON drivers_license.id = person.license_id
	
        -- Määritellään ehdot ajokorttitietojen perusteella
        WHERE car_make = 'Tesla' 
		AND car_model = 'Model S' 
		AND hair_color = 'red'
		AND height BETWEEN 65 AND 67
  	)
        
        -- Lisäksi määritellään facebook-tapahtumaa koskevat ehdot
	AND event_name = 'SQL Symphony Concert' AND date BETWEEN 20171201 AND 20171231
	GROUP BY person_id
        -- Ehtona, pitää olla 3 käyntiä eli id esiintyy tuloksissa kolme kertaa
        HAVING COUNT(person_id) = 3
	)        
```