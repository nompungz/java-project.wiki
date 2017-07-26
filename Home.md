Welcome to the java-project wiki!
20 ประเทศที่ประชากรมีอายุเฉลี่ยเยอะที่สุดในโลก

SELECT country.Name,country.Region,country.LocalName,country.LifeExpectancy
FROM country
ORDER BY country.LifeExpectancy DESC
LIMIT 20;
