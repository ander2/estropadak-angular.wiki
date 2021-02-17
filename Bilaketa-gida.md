# Emaitzen bilaketa gida

## Sarrera

Web gunearen azken bertsioarekin bilaketa sistema aurreratu bat gehitu dugu. Bilaketa hauek, talde batek, estropada baten gainean izan dituen emaitzen gainean egiten da. Emaitzak, beraz, talde eta estropadaren arabera erakutsiko dira, beti ere, estropada jokatu zen dataren arabera ordenatuta.

## <a name="eremuak"></a>Zer bilatu daiteke?
Oraintxe bertan, bilaketak eremu hauen gainean egin daitezke:

* Estropada data
* Liga
* Talde izena
* Posizioa
* Tanda
* Tandako posizioa
* Denbora

Eremu hauek nahi bezala konbinatu daitezke, erregela edota erregela multzoak eratuz, nahi dugun kontsulta sortu arte.

## Nola eratu kontsulta bat

Behin [bilaketa](http://estropadak.eus/bilaketak) pantailan gaudela, baldintzak gehitzen hasiko gara `+ Baldintza` edota `+ Baldintza multzoa` botoiak sakatuz. Oraingoz `+ Baldintza`-ren funtzionamendua azalduko dugu eta beste atal batean `+ Baldintza multzoa` azalduko dugu.

Bi logika daude balditza gehitzeko unean, `AND` eta `OR`. `AND` aukeratzen badugu, balditza guztiak beteko beharko dira emaitzetan eta `OR` aukeratzen badugu, edozein baldintza bete ezkero emaitzetan azalduko da.

`+ Baldintza` sakatu ondoren, lerro berri bat sortu dela ikusiko dugu. Lerro horrek hiru eremu izango ditu: bilaketa eremua, operazio mota eta balioa. Eremuak [aurreko atalean](#eremua) ikusi ditugu. Operazio mota, eremuaren araberakoa da, baina operazio logiko bat adierazten du: `=`, `!=`, `>`,`<`, etab. Esan bezala, aukeratzen dugun eremuaren arabera aldatu egiten dira, eremu  guztiek ez baituzte operazio guztiak onartzen.
Bukatzeko, balio bat sartu behar dugu. 

Behin baldintza bat osatuta dugula, bilaketa burutu dezakegu edota baldintzak gehitzen jarraitu. Adibide bat: `KAE1` ligan, bigarren tandan estropada jokatuz gero, estropada irabazi dutenen zerrenda atera...

<img width="653" alt="Captura de pantalla 2021-02-17 a las 23 17 42" src="https://user-images.githubusercontent.com/4135033/108275482-b6b00280-7176-11eb-9a32-2cd1283f4995.png">

`OR` logika erabiliz, beste adibide bat: Donostiarrak, KAE1 edota ETE ligatan irabazi dituen estropaden zerrenda atera...


## Baldintza multzoak erabiltzen

`+ Baldintza multzoa` sakatzen dugunean, erregela konplexuak eraiki ditzakegu eta adibide baten bidez errazago ulertu daiteke. Adibide honetan, `OR` logika eta balditza multzoak erabiliko ditugu: Donostiarra taldeak, `KAE1` edota `Euskotren` ligetan irabazi dituen estropadak zerrendatu...

<img width="690" alt="Captura de pantalla 2021-02-17 a las 23 29 19" src="https://user-images.githubusercontent.com/4135033/108276371-017e4a00-7178-11eb-98d5-1ed9b8aa30ec.png">

## Emaitzak interpretatzen

Aurreko adibidearekin jarraituta, hurrengo emaitza ikusiko dugu(ez ditugu emaitza guztiak erakutsiko):

|Data|Liga|Taldea|Estropada|Denbora|Posizioa|
|-|-|-|-|-|-|
|2015-07-19 18:30|ARC1|Donostiarra|VIII. BIXIGU EGUNA IKURRINA|19:48,78|1|
|2015-08-15 18:00|ARC1|Donostiarra|XLV BANDERA DE SANTOÑA|19:58,90|1|
|...|
|2020-07-19 11:40|euskotren|Donostiarra|Orioko XIX. Emakume Estropadak - VIII. Orio Kanpina Bandera|10:51,74|1|

Hortxe ditugu, estropada data, liga, taldearen izena, estropadaren izena, taldean eginiko denbora eta lortutako postua.

