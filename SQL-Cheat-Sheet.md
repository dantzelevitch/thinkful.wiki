WITH locations

AS 

(SELECT
		s.city city,
		AVG(s.lat) lat,
		AVG(s.long) long,
		COUNT(*) as Num_Stations
	FROM stations s
	GROUP BY 1)

SELECT  
l.city, l.lat, l.long, l.num_stations, count(*) as Num_Trips
from locations l
JOIN stations s on l.city = s.city
JOIN trips t on t.start_station = s.name
Group by 1