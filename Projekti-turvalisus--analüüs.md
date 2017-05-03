**SQL injection**
Kuna meie rakenduses hetkel küsitakse kasutajalt andmeid vähe, siis pole ka väga suurt turvariski, mis puudutab sql injection´it.
Hiljem tuleb kasutajaandmete kuvamisel sellega arvestada ja muuta andmete kuvamine turvaliseks.

(SQL injection näide Url-is: localhost:9000/users/id=134or1=1. Ka html akendesse võib keegi lisada sql injectioni nagu DROP TABLES;)

**Error messages**
Hetkel on meil vigade tuvastamiseks konsooli logitud üpriski palju infot, mis võivad muuta meie lehe ebaturvaliseks. Hiljem tuleb info konsoolist eemaldada. Hetkel on aga arenduse mõttes meile abiks.

**Password**
Hetkel pole paroolile määratud erilisi kitsendusi, meil realiseeritud kitsendus on hetkel ainult see, et parool ei tohi olla tühi string. See aga pole reaalse rakenduse mõttes turvaline parool kasutamiseks ja lubab ka väga lihtsasti parooli ära arvamist võõra isiku poolt.




