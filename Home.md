### Factify

Members:  
Kevin Kanarbik  
Tambet Uutsalu  
Martti Kakk  

On the webpage users can post awesome and funny facts about EVERYTHING.  
Other users can either 'Like' or 'Dislike' the facts. Every fact-post has its own like-dislike summed score which determins its overall position on the scoretable.

Functional requirements:  
1) Users can read and post facts.  
2) Users can like or dislike facts.  
3) Users can sort posts by popularity (like-dislike count).  
4) The most recently popular facts are seen on the frontpage.  
5) Users can comment the posts.  

## [Project plan](https://github.com/Kennu76/Factify/wiki/Projektiplaan)  

## 1. stage  
* 1.10 Repo creation and handling 
   
  [Guide](https://courses.cs.ut.ee/2017/vl/spring/Main/Koodirepositoorium)  
**Action:**  
Everybody commits something and shows activity.  
This can be witnessed [here](https://github.com/Kennu76/Factify/graphs/contributors)
  
* 3.5 Testing enviroment  
  
  [Guide](https://courses.cs.ut.ee/2017/vl/spring/Main/Testkeskkond)  
**Action:**  
The main page will show a random fact. [Link](http://factify.herokuapp.com/index.html)  
The user can log in or register new account. [Link](http://factify.herokuapp.com/login.html)  
The user can go to the settings page and set account details. [Link](http://factify.herokuapp.com/settings.html)  
The user can go to a page which shows most popular facts and most popular users. [Link](http://factify.herokuapp.com/b   est.html)  
The user can got to a page which shows the newest facts. [Link](http://factify.herokuapp.com/newest.html)  
* 2.10 Prototype
  
  [Prototype](https://github.com/Kennu76/Factify/wiki/Prototype)  
* 3.6 Projectplan  
  
  [Project plan](https://github.com/Kennu76/Factify/wiki/Projektiplaan)  

## 2. stage
* 1.1 Andmete salvestamine andmebaasi <sup>1</sup>  
  [Guide](https://courses.cs.ut.ee/2017/vl/spring/Main/Andmebaas)
* 1.2 Andmebaasi andmete esitamine (sh. JOIN lause) <sup>2</sup>  
  [Guide](https://courses.cs.ut.ee/2017/vl/spring/Main/Andmebaas)
* 1.3 Agregeeritud andmete esitamine <sup>3</sup>  
  [Guide](https://courses.cs.ut.ee/2017/vl/spring/Main/Andmebaas)
* 1.4 Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele
* 1.6 Interaktiivne ehk rakendusesisene abiinfo - tabelis faktide kuupäeva näitamine
  
<sup>1 2 3</sup>
(1.2, 1.3)  
[Best facts query](https://github.com/Kennu76/Factify/blob/master/app/repositories/bestFactsRepository.js)  
[Best facts view](https://github.com/Kennu76/Factify/blob/master/client/views/best.hbs),   
(1.1)  
[Create facts](https://github.com/Kennu76/Factify/blob/master/client/views/create-fact.hbs)  
[Create facts query](https://github.com/Kennu76/Factify/blob/master/app/lib/model.js#L102-L108)  


  
