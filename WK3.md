***Assignment #03  **  


1. 파일설치

![1 파일설치](https://user-images.githubusercontent.com/112931920/190948417-4b165383-41fd-4d46-a85d-c2f143838db3.JPG)  

2. st_read  

![2 shapefile 저장](https://user-images.githubusercontent.com/112931920/190948451-3738b7a0-c014-425b-ad22-95b2582ea055.JPG)

3. summary  

![3 shapefile 요약](https://user-images.githubusercontent.com/112931920/190948525-e0b959e6-1859-4e49-b003-30c0a4fc1753.JPG)

4. plot

![4 plot shape](https://user-images.githubusercontent.com/112931920/190948540-19b57824-19df-4a08-b883-ada9ffcd55b4.JPG)


5. library(sf)

![5](https://user-images.githubusercontent.com/112931920/190948547-a1318adb-bdae-4020-9e7c-acd9a317bd44.JPG)

6. mycsv 설정

![6](https://user-images.githubusercontent.com/112931920/190948569-2b592791-0b53-4a24-ac2a-004ca5c9cc9b.JPG)

7. mycsv 오류해결 (locale)

![7  오류해결](https://user-images.githubusercontent.com/112931920/190948572-61865a75-84e5-4aa3-ba64-e49a20be8c14.JPG)

8. mycsv 호출

![8  mycsv](https://user-images.githubusercontent.com/112931920/190948578-89d07e19-ae3c-4e43-9135-f87eb46f5f67.JPG)

9.merge

![9 merge](https://user-images.githubusercontent.com/112931920/190948579-d18658fe-dfae-4c6e-b528-a395c794c072.JPG)

10.library(tmap)

![10](https://user-images.githubusercontent.com/112931920/190948581-006201bc-1605-4846-a726-fe139dc3adb6.JPG)

11.st_write

![11](https://user-images.githubusercontent.com/112931920/190948585-c512174b-88cb-4da0-b3dc-fa6042e0ec68.JPG)

12.db_Connect

![12](https://user-images.githubusercontent.com/112931920/190948596-1eb49096-bc47-4541-89ec-ef38b5afc3c0.JPG)

13.dblisttable

![13](https://user-images.githubusercontent.com/112931920/190948603-76f3fb8b-9e3d-4b6c-940d-0392bb5f6c9b.JPG)

14.dbDisconnect

![14](https://user-images.githubusercontent.com/112931920/190948606-b2b1bfa7-735b-40ee-a9a3-1d5cf5dc9d24.JPG)

# **script**

`install.packages(c("sf", "tmap", "tmaptools", "RSQLite", "tidyverse"), `
                 `repos = "https://www.stats.bris.ac.uk/R/")`
`library(sf)`
`shape <- st_read("C:/measure/wk1/statistical-gis-boundaries-london/statistical-gis-boundaries-london/ESRI/London_Borough_Excluding_MHW.shp")`


`summary(shape)`
`plot(shape)`
`library(sf)`
`shape %>% `
  `st_geometry() %>%`
  `plot()`

`library(tidyverse)`
`mycsv <-  read_csv("C:/measure/wk1/fly-tipping-borough1.csv",skip = 1 ,locale=locale(encoding="latin1"))`

`mycsv`

`shape <- shape%>%`
  `merge(.,`
        `mycsv,`
        `by.x="GSS_CODE", `
        `by.y="code")`

`shape%>%`
  `head(., n=10)`

`library(tmap)`
`tmap_mode("plot")`
`shape %>%`
  `qtm(.,fill = "2011-12")`

`shape %>%`
  `st_write(.,"C:/measure/wk1/wk1.gpkg","fly-tipping-borough1.csv",`
           `delete_layer=TRUE)`

`library(readr)`
`library(RSQLite)`

`con <- dbConnect(RSQLite::SQLite(),dbname="C:/measure/wk1/wk1.gpkg")`

`con %>%`
  `dbListTables()`

`con %>%`
  `dbWriteTable(.,`
               `"original_csv",`
               `mycsv,`
               `overwrite=TRUE)`

`con %>% `
  `dbDisconnect()`

15. end
