### Step_1:
Navigate into CustomerDatabaseRMI\src\main\java\application\

Run command 
`javac api\CustomerService.java api\AlbumService.java dto\CustomerDTO.java dto\AlbumDTO.java dto\ArtistDTO.java dto\SongDTO.java`

### Step_2:
Navigate into CustomerDatabaseRMI\src\main\java\

Run command 
`jar cf sharedrmi.jar sharedrmi\application\api\CustomerService.class sharedrmi\application\api\AlbumService.class sharedrmi\application\dto\CustomerDTO.class sharedrmi\application\dto\AlbumDTO.class sharedrmi\application\dto\SongDTO.class sharedrmi\application\dto\ArtistDTO.class`






