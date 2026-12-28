# how to create 
1. first go to resource gp
2. click create
3. search data factory
4. click create
5. name : naam daal de
6. area if student toh korea central
7. then create kar de 

2.58.00
# how to tranfer file from src to dest 
1. storage account or data lake m ja res gp m mil jayega  
2. left side pe data storage
3. container click
4. container bana do example ke liye dest and src name se 
5. then src open
6. create a directory
7. upload a file csv there

Second phase
1. go to dta factory
2. launch studion click
3. yaha pe kuch cheeze hongi left side pe lets understand
  - Author pe tu pipline banata hai yahi pe tu kaam karta
  - monitor pe tu monitor
  - manage : tu link service bana sakta github ya teri bahar ki website se yaha kisi api se
4. ab tu manage pe ja
5. click linked services
6. new click  : you will see many services jisse tu inko connect kar sakta
7. search data lake
8. click Azure Data Lake Storage Gen2
Yaha pe tu name bhi de sakta linked service ka 
9. slect your subscription
10. storage account jaha pe save kiya uska name drop down m select

## How to create pipelines 
1. Go to Author : In data fatory ANd go to its studio
2. Pipelines : Create new pipeline
3. Activities mein left side
4. Expand move and transform
5. Copy data Drag to window
6. In General timeout , Retry ,Retry interval You can set it acc to you
7. Go to source
8. CLick new
9. Search Data lake then click
10. select format csv for this instance
11. Now ab tu select karega Linked service ka name jo tune upar banayi thi
12. File path : yaha pe Src wala container select kar le
13. First row as header will b checked
14. import scehma pe none
15. Click ok

Now we schoose dest 
1. Source ke bagal mein sink ye hi dest
2. Click new
3. search data lake
4. click data lake
5. Choose format csv
6. select same linked services
7. file path m dest ko chun le
8. yaha pehele dest chun le aage ke folder ya path m tu apne man se koi folder bhi de sakta and last m file name
9. yaha pe dekh maine csv/dest de diya so ab dest wale container mein csv/dest aise folder strc ke andar save tu file name bhi de sakta varana random pick leg ye
<img width="597" height="547" alt="image" src="https://github.com/user-attachments/assets/f339b461-4b08-46f1-9b0f-5d6d0c87cb9c" />
10. Most imp : click none in import schema pe
11. click debug
12. then tere pas output ayega and sucess tera copy data set 

# How to upload csv from git to kahi pe 

1. ek cheez pipeline mein activities hoti
2. activites m copy data drag to main
3. source
4. click new
5. search http
6. select data type jo move
7. linked service if already select vo http wali varana
8. create new linked service
9. base url mein https://raw.githubusercontent.com sirf itna part ye github ke raw pe click ke baad
10. create
11. now linked service is created now relative url mein : keshav123333/azure_Data_eng/refs/heads/main/azure_data_fatory/BigMart%20Sales.csv <img width="816" height="635" alt="image" src="https://github.com/user-attachments/assets/5cde9284-2bc6-4d1e-b43d-7e4a9d7f5c31" />
12. now sink m ja same upar jaisa click new
13. then linked service mein vo purana wala storage account pe jo src det banaya tha vo use
14. ab sun browse click toh tere pAs option ki dest folder chun le uss container or data lake ke andar jo dest tune banaya tha container usse then file path and iss baar filename bhi de de kyonki if git apna deault use toh bahut sare heirachy folder ban jate
15. bas then debug click kar le 

