Zirkuitu digitaletan, une erabakigarria goranzko ertza da. 

Zer da seinalearen ertza?

Dakigunez, seinale digitalak karratu itxura du. Seinalearen balioa 0tik 1era aldatzen da. Aldaketa hori une jakin batean ematen da eta lerro bertikal baten bidez adierazten da. Seinale digitalaren bi lerro bertikalei “ertz” edo “saihets” esaten zaie. Seinalea 0tik 1era aldatzen den uneari goranzko ertza esaten zaio eta 1etik 0ra aldatzen denari beheranzko ertza.

Zertarako erabiliko dugu ertza?

Zirkuitu digitaletan memoriek erlojuaren seinalea behar dute eragiketak egin ahal izateko. Horrela, plakaren erlojuak erabakiko du memoriek noiz egingo dituzten eragiketak eta, hortaz, noiz aldatuko diren memorien irteerako bitak. Gure zirkuituetan, erlojuaren pultsuak gora egiten duen bakoitzean, goranzko ertzean, memorien irteerako datua alda dezakegu.

Hori guztia adibide baten bidez aztertuko dugu. 

3 biteko zenbatzailea

Azpiko irudian, 3 biteko zenbatzailea adierazten da. Gure zenbatzaileak bi sarrera eta irteera bakarra du: 

plakaren ordulariaren sarrera, clk 
gaitu edo enable sarrera, ena 
3 biteko irteera, z[2:0] busa. 

3 biteko zenbatzaileak 0tik 7ra zenbatuko du. Guk nahi dugu zenbaketa hori automatikoa izan dadila eta zenbaketaren emaitza FPGAren ledetan adieraztea. Horretarako, sarrerak honela kontektatuko ditugu: 
12 MHz-ko periodoa duen FPGA plakaren erlojuaren seinalea zenbatzailearen clk sarreran
4 segundoko periodoa duen ordularia enable sarreran
zenbatzailearen irteera, 3 biteko busa, plakaren ledetan


Zirkuitu digitala FPGAn kargatu ondoren, zera ikusiko dugu:

BIDEOA

Baina nola funtzionatzen du zenbatzaileak?

Zenbatzeko agindua enable sarrerak emango du. Horrela, zenbatzaileak bere balioa 1ean handituko du, erloju-pultsua goranzko ertzean dagoenean eta enable sarreratik 1 balioa sartzen denean.


Gure zirkuituan 4 segundoko periodoa duen ordularia konektatu dugu enable sarreran. Ordulari horrek 4 segundoro pultsu bat igorriko du enable sarrerara. Ordulariak sortutako pultsua motz-motza da, instant batekoa besterik ez. 

Beraz, zenbatzaileak 1 balioa gehituko du 4 segundoro irteeran.


3 biteko zenbatzailearen adibidearen bidez, zera ondorioztatuko dugu: 

Gure zirkuitu digitaletan, une erabakigarria clk-ren goranzko ertza da. Izan ere,    memorietan ezin daitezke eragiketak egin FPGAren clk-ren goranzko ertzean baino. 
 
Oharra: Zirkuitu digitaletan eragiketak sinkronisatzeko, clk-ren goranzko zein beheranzko ertza erabil daiteke. Hori bai, zirkuitu berean bien arteko hautua egin beharko dugu, hau da, goranzko ertza edo beheranzko ertzaren artean. Gure zirkuitu guztietan goranzko ertza erabiliko dugu.
