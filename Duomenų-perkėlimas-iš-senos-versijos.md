<p><strong>Įmonės duomenų bazės perkėlimas i&scaron; senos versijos</strong></p>
<div><em><strong>Perkelti visus įmonės duomenis i&scaron; senos į naują versiją įmanoma tik jei nebuvo naudota prekių apskaita.</strong></em></div>
<div>&nbsp;</div>
<div>Atkreiptinas dėmesys, kad ry&scaron;ium su euru nuo 2015&nbsp;metų reikės naujos įmonės (duomenų bazės), kurioje bus nauja bazinė valiuta ir į kurią bus perkeliama tik konvertuoti likučiai.</div>
<div>&nbsp;</div>
<div>Duomenų perkėlimui bus reikalingas MySQL serveris, kurį galite atsisiųsti <a title="MySQL serverio parsisiuntimas" href="http://dev.mysql.com/downloads/windows/installer/5.6.html" target="_blank"> čia</a> (jei neturite instaliuoto su sena programos versija).</div>
<div>&nbsp;</div>
<div>Atkreiptinas dėmesys, kad bandant konvertuoti duomenis į naują versiją pagal žemiau apra&scaron;ytus žingsnius MySQL serveryje turi būti I&Scaron;JUNGTAS strict mode. Kaip i&scaron;jungti strict mode, galite paskaityti&nbsp;<a title="kaip i&scaron;jungti mysql strict mode" href="https://support.realtyna.com/index.php?/Knowledgebase/Article/View/535/0/how-can-i-turn-off-mysql-strict-mode" target="_blank">čia</a>.</div>
<div>&nbsp;</div>
<div>
<div>Jei norit pereiti prie darbo be serverio ir kartu i&scaron;saugoti nepaliestus duomenis senoje versijoje, tada žingsniai sekantys:</div>
</div>
<ol>
<li>
<div>Pasidarot atsarginę kopiją senoje versijoje;</div>
</li>
<li>
<div>Naujoje versijoje login formoje pasirenkate naujas vartotojas ir i&scaron;siskleidusioje formoje užpildote prisijungimo prie sql serverio duomenis kaip senoje versijoje: Ry&scaron;io technologija - Tiesioginis ry&scaron;ys; SQL serverio adresas - teigtina localhost; SQL serveio portas - teigtina 3306; SQL serverio tipas - MySql Serveris; DB pavadinimo bazė - financial (daugmaž bet koks angli&scaron;komis raidėmis žodis, ilgesnis nei 5 simboliai ir ne 'apskaita', prie&scaron;ingu atveju nauja versija įsibraus į senos daržą); Vartotojo vardas - teigtina root; Slaptažodis - koks yra.</div>
</li>
<li>
<div>Prisiloginę nauja versija prie sql serverio atkuriate i&scaron; atsarginės kopijos duomenis.</div>
</li>
<li>
<div>Bendras\DB struktūra -&gt; Tikrinti -&gt; Taisyti; &Scaron;i operacija esant dideliam duomenų kiekiui gali užtrukti keliolika minučių. Nepavykus operacijai ("i&scaron;metus" klaidą) duomenų bazė dažniausiai sugadinama, todėl pakartotinis bandymas neturi jokios prasmės ir baigsis nieko nesakančia klaida. Prie&scaron; bandant pakartoti &scaron;į žingsnį būtina i&scaron;trinti atitinkamą įmonę ir i&scaron; naujo ją įkrauti i&scaron; atsarginės kopijos.</div>
</li>
<li>
<div>Pažiūrėkite, koks yra atkurtos įmonės duomenų bazės pavadinimas, tas matosi Bendras\Naikinti įmones formoje.</div>
</li>
<li>
<div>Uždarote programą ir pasileidžiate kitą programą - AccMigration; Pastaroji turėtų būti meniu, o jei nebus, rasite program files folderyje prie kitų Apskaita5 failų.</div>
</li>
<li>
<div>&Scaron;ioje programoje skyriuje MySQL prisijungimo duomenis vėl suvedate tuos pačius duomenis, kaip prie&scaron; tai kuriant naują vartotoją Apskaita5 (serverio adresas, portas, vartotojo vardas, slaptažodis), grafoje duomenų bazėje įra&scaron;ote pavadinimą, kurį pažiūrėjot 5 žingsnyje. Skyriuje SQLite prisijungimo duomenys spaudžiate mygtuką su daugta&scaron;kiu ir sugalvojate, kaip užvadinti failą ir kur jį pasidėti (ir po to neužmir&scaron;ti).</div>
</li>
<li>
<div>Įsitikinate, kad ta&scaron;kas yra ant pasirinkimo MySQL -&gt; SQLite ir spaudžiate mygtuką Migruoti. &Scaron;i operacija esant dideliam duomenų kiekiui gali užtrukti iki pusvalandžio.</div>
</li>
<li>
<div>Gautą failą perkeliame į program files Apskaita5 folderyje esantį folderį Data.</div>
</li>
<li>
<div>Pasileidžiate Apskaita5 be serverio ir matote savo įmonę.</div>
</li>
</ol>