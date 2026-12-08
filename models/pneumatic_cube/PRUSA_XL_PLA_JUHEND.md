# Pneumaatilise kuubi printimine ja viimistlus

## Praegune v06 kordusprint

Ava [Prusa XL 3MF](../../output/pneumatic_cube/pneumatic_cube_v06_fine_xl_pla.3mf)
või [XL 5T 3MF](../../output/prusa_xl_5t_pla_04/pneumatic_cube_v06_fine_XL5T_0p4_PLA_Tool1.3mf)
projektina koos seadetega. 5T versioon kasutab tööriista 1, 0,4 mm düüsi
ja PLA-d. Olemas on ka [XL 5T G-code](../../output/prusa_xl_5t_pla_04/pneumatic_cube_v06_fine_XL5T_0p4_PLA_Tool1.gcode).

Kuup toetub 45° nurga all pikale alumisele servale. Esimese kihi kiirus on
20 mm/s ja 12 mm välimine nakkääris on detailiga ühendatud. Esimese kihi
kõrgus on 0,20 mm ja düüsitemperatuur 215 °C. Järgmised mudelikihid on
0,10 mm ja düüsitemperatuur on 210 °C. Ventilaator töötab alates kolmandast
kihist täiskiirusel. Viilutaja aeglustab lühemaid, alla 15 sekundi kihte.

XL 5T printimise hinnang on 49,05 g ja 8 h 1 min. Väliseid tugesid kulub
1,57 g ning need lõpevad 5,95 mm kõrgusel. Kontrollitud tugirajad jäävad
õõnsusest ja avadest välja. Sillakiirus on 18 mm/s. Pinna viimistlus vajab
prooviprindil kontrollimist.

## Varasema v04 failid ja seaded

Ava [v04 Prusa XL 3MF](../../output/pneumatic_cube/pneumatic_cube_v04_xl_pla.3mf)
või [v04 Prusa XL 5T 3MF](../../output/prusa_xl_5t_pla_04/pneumatic_cube_v04_XL5T_0p4_PLA_Tool1.3mf)
projektina koos seadetega. 5T versioon kasutab tööriista 1. Mudel on pööratud
45° paremale alumisele servale. 90° sillanurk suunab sillad üle ülemise
harja lühikese ava.

Ühe tööriistaga printimise hinnang on **25,70 g ja 3 h 23 min 12 s**.
Väliste tugede hinnang on 1,79 g. Toed lõpevad 5,8 mm kõrgusel ning
proovivõtus ei ulatunud tugirajad avadesse ega õõnsusse. Pikim mõõdetud
toestamata sillalõik oli 3,54 mm. Tugevus ja membraani sobivus vajavad
prooviprinti.

## Varasema v03 failid ja seaded

Ava [v03 Prusa XL 3MF](../../output/pneumatic_cube/pneumatic_cube_v03_xl_pla.3mf)
või [v03 Prusa XL 5T 3MF](../../output/prusa_xl_5t_pla_04/pneumatic_cube_v03_XL5T_0p4_PLA_Tool1.3mf)
projektina koos seadetega. 5T versioon kasutab tööriista 1. Mudel on pööratud
45° paremale alumisele servale.
Valitud 0,4 mm düüsi ja PLA töö hinnang on 144,80 g ja 11 h 14 min 48 s,
millest 1,79 g kulub tugedele. Ülevaadatud töörajal lõppesid toed
5,8 mm kõrgusel ja jäid kanalitest ning õõnsusest välja.

## Varasema v02 failid ja seaded

**Prindi serv all, 45° pöördega.** STL ja 3MF on juba õiges asendis. Vali printerile
vastav 3MF ja ava see PrusaSliceris **projektina koos seadetega**. Projekt sisaldab toe lubajat alumise serva juures ja
toe blokeerijat sfäärilises õõnsuses.

- [Prusa XL ühe tööriistaga, 0,4 mm, PLA](../../output/pneumatic_cube/pneumatic_cube_xl_pla.3mf).
- [Prusa XL 5T, 0,4 mm, PLA, tööriist 1](../../output/prusa_xl_5t_pla_04/pneumatic_cube_v02_XL5T_0p4_PLA_Tool1.3mf).
  Samale seadistusele on olemas [v02 G-code](../../output/prusa_xl_5t_pla_04/pneumatic_cube_v02_XL5T_0p4_PLA_Tool1.gcode).

Viilutus on tehtud PrusaSlicer 2.9.7 ja Generic PLA-ga. Põhiseaded on 0,15 mm kiht,
0,20 mm esimene kiht, viis perimeetrit, 18% Gyroid-täide, 6/6 täiskihti,
8 mm brim ja Snug-toed ainult aluselt. Automaatne tugede paigutus on välja
lülitatud. Toe ülalt ja alt kontaktvahe on 0,25 mm ning XY-vahe 0,40 mm.
Sillad prinditakse kiirusega 20 mm/s ja 100% sillajahutusega.

XL 5T hinnang on **10 h 50 min 31 s ja 139,74 g PLA-d**. Toed on umbes 1,55 g.
Analüüsitud G-code'is on tugirajad ainult kuubist väljaspool ja allpool 5,8 mm.
Teise düüsi või materjali korral viiluta uuesti ja kontrolli toe juhisruumalasid.

Eemalda brim ja välised toed pärast jahtumist. Vaata ja katsu kõik avaääred üle
nii väljast kui ka seest. Silu õmblused, teravad kihiservad ja toejäägid enne
membraani paigaldamist. Märgi prooviprindi juures üles sillad, avade pinna
kvaliteet ja membraani paisumine eri avadest. Sfäärilise õõnsuse mõju
membraanile pole veel füüsiliselt mõõdetud.
