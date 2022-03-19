### Step_1:
Navigate into CustomerDatabaseRMI\src\main\java\application\

Run command 
`javac api\CustomerService.java api\AlbumService.java dto\CustomerDTO.java dto\AlbumDTO.java dto\ArtistDTO.java dto\SongDTO.java`

### Step_2:
Navigate into CustomerDatabaseRMI\src\main\java\

Run command 
`jar cf sharedrmi.jar sharedrmi\application\api\CustomerService.class sharedrmi\application\api\AlbumService.class sharedrmi\application\dto\CustomerDTO.class sharedrmi\application\dto\AlbumDTO.class sharedrmi\application\dto\SongDTO.class sharedrmi\application\dto\ArtistDTO.class`


### bei Error
`jar : the term 'jar' is not recognized as the name of a cmdlet, function, script file, or operable program. check the spelling of the name, or if a path was included, verify that the path is correct and try again. at line:1 char:1 + jar + ~~~ + categoryinfo : objectnotfound: (jar:string) [], commandnotfoundexception + fullyqualifiederrorid : commandnotfoundexception`

Add Path Variable 
![image](https://user-images.githubusercontent.com/93211011/159141340-12721d0a-983a-4415-bee5-6e769d4be34d.png)
and
![image](https://user-images.githubusercontent.com/93211011/159141359-d74e9bd0-f972-487a-a3b2-2c9790d7cb27.png)




