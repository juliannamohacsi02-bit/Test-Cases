# Test-Cases
Hungarian  
  
**HIPOTETIKUS TESZTESETEK**  
  
**1. Teszteset:**

**TC ID:** TC-RENDELÉS-002  
**Teszt megnevezése:** Sikeres rendelés leadása vendég vásárlóként utánvéttel  
**Teszt típusa:** Manuális/ Pozitív  
**Prioritás:** High  
**Környezet:** Google Chrome, Windows 11  
**Előfeltételek:** A felhasználó nincs bejelentkezve, a kosár üres, elérhető legalább egy készleten lévő termék  
**Tesztadat:** tetszőleges készleten lévő termék, Név: Teszt Elek, Email: example@example.com, Szállítási cím: 1111 Budapest, Példa utca 1.  
**Végrehajtási lépések:**  
	1. Egy kiválasztott terméket rakjon be a kosárba.  
	2. Lépjen a kosár oldalra, majd kattintson a „Tovább a pénztárhoz” gombra.  
	3. Válassza ki, hogy vendégként szeretne rendelni.  
	4. Adjon meg érvényes nevet, e-mail-címet, szállítási címet.  
	5. Válassza ki az utánvétel fizetési módot.  
	6. Kattintson a „Megrendelés elküldése” gombra.  
**Elvárt eredmény:** Megjelenik egy sikeres rendelést visszaigazoló oldal egy egyedi rendelési azonosítóval. A megadott e-mail-címre megérkezik a visszaigazoló e-mail. A rendelés megjelenik az adatbázisban.


**2. Teszteset:**

**TC ID:** TC-KOSAR-004  
**Teszt megnevezése:** Termék törlése a kosárból  
**Teszt típusa:** Manuális/ pozitív  
**Prioritás:** High  
**Környezet:** Google Chrome, Windows 11  
**Előfeltételek:** A kosárban legalább egy termék van  
**Tesztadat:** Termék: Piros kabát  
**Végrehajtási lépések:**  
	1. Nyissa meg a kosár oldalt.  
	2. Kattintson a termék mellett található „Törlés” ikonra.  
**Elvárt eredmény:** A kosárban a kitörölt termék többé nem jelenik meg, illetve a kosár végösszege és darabszáma helyesen frissül.


**3. Teszteset:**

**TC ID:** TC-REND-021  
**Teszt megnevezése:** Rendelés megkísérlése üres kosárral  
**Teszt típusa:** Manuális/ negatív  
**Prioritás:** Medium  
**Környezet:** Google Chrome, Windows 11  
**Előfeltételek:** A kosárban nincs termék  
**Tesztadat:** -
**Végrehajtási lépések:**  
	1. Nyissa meg a kosár oldalt, amiben nincsen termék.  
	2. Próbálja meg elindítani a rendelési folyamatot a „Pénztár” gombra kattintva.  
**Elvárt eredmény:** Nem lehet elindítani a rendelési folyamatot, a Pénztár gomb nem kattintható.


**4. Teszteset:**

**TC ID:** TC-01  
**Név:** Sikeres időpontfoglalás regisztrált felhasználóként  
**Teszt típusa:** Manuális / pozitív  
**Prioritás:** High  
**Előfeltétel:** Regisztrált felhasználó, létezik legalább egy szolgáltatás szabad időponttal  
**Tesztadat:** Szolgáltatás: Hajvágás, Időpont: 2027.01.10. 10:00
**Tesztlépések:**   
	1.Bejelentkezés után válasszon ki egy szolgáltatást és egy időpontot.  
	2.Indítsa a foglalási folyamatot  
	3.Töltse ki a személyes adatokat majd rányom a foglalás gombra.  
	4.Ellenőrzze a weboldal visszajelzését és a visszaigazoló e-mailt.  
**Elvárt eredmény:** A felhasználó foglalása visszaigazolásra kerül e-mailben és a rendszerben visszaigazolt státusza van.


**5. Teszteset:**

**TC ID:** TC-02  
**Név:** Foglalási kísérlet már lefoglalt időpontra  
**Teszt típusa:** Manuális / negatív  
**Prioritás:** High  
**Környezet:** Google Chrome, Windows 11  
**Előfeltétel:** Legalább egy már foglalt időpont.  
**Tesztadat:** Szolgáltatás: Hajvágás, Foglalt időpont: 2027.01.10. 10:00  
**Tesztlépések:**   
	1.	Válasszon ki egy szolgáltatást a szolgáltatások listájából.  
	2.	Próbáljon meg rákattintani vagy kiválasztani egy már lefoglalt időpontot.  
**Elvárt eredmény:** A rendszer nem engedi, hogy már lefoglalt időpontra újabb foglalást indítsunk. Hibaüzenetet ír ki arról, hogy az időpont már foglalt.  


**6. Teszteset:**

**TC ID:** TC-03  
**Név:** Kötelező mezők üresen hagyása  
**Teszt típusa:** Manuális / negatív  
**Prioritás:** Medium  
**Környezet:** Google Chrome, Windows 11  
**Előfeltétel:** A felhasználó már kiválasztotta a szolgáltatást és a szabad időpontot, és megnyitotta a foglalási adatok megadására szolgáló oldalt.  
**Tesztadat:** Érvényes név: Teszt Elek, Érvényes e-mail-cím: example@example.com, Érvényes telefonszám: +36301111000  
**Tesztlépések:**   
	1. Hagyja üresen a Név, E-mail-cím és Telefonszám mezőket, majd kattintson a „Foglalás véglegesítése” gombra.  
	2. Ismételje meg a műveletet úgy, hogy egyszerre csak egy kötelező mezőt hagy üresen, a másik kettőbe érvényes tesztadatot ír.  
	3. Ismételje meg a műveletet úgy, hogy egyszerre két kötelező mezőt hagy üresen, a harmadikba érvényes tesztadatot ír.  
**Elvárt eredmény:** A rendszer nem engedi a foglalás véglegesítését, és piros hibaüzenettel jelzi a problémát. A hibás mezők legyenek jellőlve, de a heyesen kötöltött mezők maradjanak érintetlenek.


**7. Teszteset:**

**TC ID:** TC-04  
**Név:** Foglalás lemondása 24 órán belül (regisztrált felhasználóval)  
**Teszt típusa:** Manuális / Negatív  
**Prioritás:** Medium  
**Környezet:** Google Chrome, Windows 11  
**Előfeltétel:** Regisztrált felhasználónak létezik egy már visszaigazolt foglalása, és a lefoglalt időpont 24 órán belül esedékes. A felhasználó be van jelentkezve.  
**Tesztadat:** Szolgáltatás: Hajvágás  
**Tesztlépések:**   
	1. Nyissa meg a felhasználói fiókjában a Foglalásaim menüpontot.  
	2. Válassza ki azt az aktív foglalást, amely 24 órán belül esedékes.  
	3. Kattintson a Foglalás lemondása gombra.  
	4. Ellenőrizze a foglalás státuszát.  
**Elvárt eredmény:** A rendszer nem engedi a foglalás lemondását.


**8. Teszteset:**

**TC ID:** TC-05  
**Név:** Foglalás módosítása olyan időpontra, ami már foglalt (regisztrált felhasználóval)
**Teszt típusa:** Manuális / negatív  
**Környezet:** Google Chrome, Windows 11  
**Prioritás:** High  
**Előfeltétel:** Regisztrált felhasználónak létezik már egy visszaigazolt foglalása és létezik az adott szolgáltatáshoz másik már lefoglalt időpont. A felhasználó be van jelentkezve.  
**Tesztadat:** Szolgáltatás: Hajvágás, Már foglalt időpont: 2027.01.10. 14:00 Eredeti időpont: 2027.01.10. 10:00  
**Tesztlépések:**  
	1. Nyissa meg a felhasználói fiókjában a Foglalásaim menüpontot.  
	2. Válassza ki azt az Aktív foglalást, és kattintson a Foglalás módosítása gombra.  
	3. Az időpontválasztó listában próbáljon meg kiválasztani olyan időpontot, amely már foglalt, és véglegesíteni a módosítást.  
**Elvárt eredmény:** A rendszer nem engedi a foglalás időpontjának módosítását. A már foglalt időpont nem választható ki, és az eredeti foglalás időpontja változatlan marad.


**9. Teszteset:**

**TC ID:** MENT-002  
**Név:** Videó mentési funkció  
**Teszt típusa:** Manuális / Pozitív  
**Prioritás:** Medium  
**Környezet:** Google Chrome, Windows 11  
**Előfeltétel:** Be van jelentkezve egy felhasználóval, legalább egy lejátszási lista létezik, elérhető egy tetszőleges videó.  
**Tesztadat:** Email: example@example.com, Jelszó: Jelszo123, Lejátszási lista: Kedvencek, Videó: Teszt  
**Tesztlépések:**  
	2. Nyisson meg egy tetszőleges videót.  
	3. Kattintson a videó alatti mentés gombra.  
	4. Válasszon ki egy lejátszási listát. 
	5. Nyissa meg a lejátszási listát, és ellenőrizze a tartalmát.
**Várt eredmény:** Az elmentett videó a kiválasztott lejátszási listába kerül. Sikeres mentést jelző visszajelzést kap.  



**10. Teszteset:**

**TC ID:** PSW003  
**Teszteset neve:** Hibaüzenet megjelenése hibás bejelentkezési adatok megadásakor  
**Teszt típusa:** Manuális / Negatív  
**Környezet:** Google Chrome, Windows 11  
**Prioritás:** High  
**Előfeltétel:** A felhasználó nincs bejelentkezve.    
**Tesztadat:** E-mail-cím: example@example.com, Hibás jelszó: Hiba123  
**Tesztlépések:**  
	1. Lépjen a bejelentkezés felületre.  
	2. Adjon meg e-mail-címet és hibás jellszót.    
	3. Kattintson a Bejelentkezés gombra.  
**Várt eredmény:** A bejelentkezés nem sikerül, és a felhasználó a bejelentkezési oldalon marad. Hibaüzenet jelenik meg.
