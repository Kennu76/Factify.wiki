# Optimization
### Lehitseja mõõdetud info enne optimeerimist  
Igal lehel laetakse samad scriptid ja css, ehk pole mõtet mitut lehte vaadata.
Kõik mõõtmised tehtud esielehel.  

Enne optimimeerimist :  
![Before](http://i.imgur.com/shSDfTx.png)   
**Päringuid**: 23  
**Andmemaht**: 387 KB  
**Laadmisaeg**: 829ms  
  
### Google PageSpeed Insight enne optimeerimist  
Desktop:  
![Before](http://i.imgur.com/nYXwGPq.png)  
Mobile:  
![Before](http://i.imgur.com/tpOBh8f.png)




### Optimeerimine  
Google PageSpeed-st väljatoodutest said parandatud:
1. **Minify CSS** - css minifitseeritud ja pakitud ühte faili, 3 faili -> 1 fail, 151KB ->114KB. 
2. **Minify Javascript** - javascript minifitseeritud ja pakitud ühte faili. 4 faili -> 1 fail, 11KB->6KB
3. **Leverage Browser Caching** - javascript ja css failide päringute vastustele lisatud "Cache-Control" ja "ETag" päised. Staatiliste failide laadmine peale esimest korda kiirem.
4. **Prioritize visible content** ja **Eliminate render-blocking Javascript and CSS in above-the-fold content** - kõik <script> tag-id läksid <head> tag-st vahetult enne <body> tagi. 
5. **Enable compression** - javascripti ja css failid gzippitud. 120KB -> 21KB.
  
Ei parandanud : 
1. **Leverage browser cache https://factify.herokuapp.com/facts/next ja kolmandate osapoolte teekide kohta** - https://factify.herokuapp.com/facts/next peab igakord uue fakti andma, ehk ei saa mällu jätta ja kolmandate osapoolte teekidel on tegelikult maximum-age määratud.
2. **Minify HTML** ja **Compress HTML** - kuna html'i on väga vähe ja ei sisalda inline javascripti või css'i siis kasu oleks väga väike.
3. **Eliminate render-blocking CSS in above-the-fold content** - kuna ei tohi kasutada inline css-i ja leht on ehitatud bootstrapiga, ei leidnud head lahendust selle jaoks. 
4. Millgipärast jäi mobiili tab'i alles "Eliminate render-blocking Javascript and CSS in above-the-fold content" javascripti script tagide kohta, kuigi kõik script tagid on vahetult enne </body> tag'i. Võimalik põhjus see, et hiljem lisatakse elemente juurde, mis on pärast neid <script> tag'e ning see ajab selle segadusse.

### Peale optimiseerimist  
Veebilehitseja mõõtmised:  
![After](http://i.imgur.com/ahOWjCm.png)   
**Päringuid**: 18 (-5)  
**Andmemaht**: 188KB (-199KB)  
**Laadmisaeg**: 576ms (-253ms)  

Google PageSpeed Insights :  
![After](http://i.imgur.com/GRCOj9p.png)  

Kõige kasulik optimiseering oli css'i gzippimine. (Suurus vähenes 114KB pealt 19KB peale).  
Server asub USA-s ning sellepärast võtab laadimine ka veidi kauem aega.
