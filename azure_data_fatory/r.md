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



# In a container if multiple files but tu kuch files hi reporting team ko dena chata toh ye use 

##  how to get meta data
1. go to data res gp m data factory pe jo tune banaya
2. launch studio
3. click author
4. left click on pipline
5. click new
6. activites m search get meta
7. go to settings
8. click new
9. search data lake then select format csv
10. linked service vo wali chun jo tune upar jisme storage account or data lake pe jo uss container pe banaya tha tune upar
11. yaha file path m vo folder select jiska META DATA CHAIYE yaha pe ek cheez like maan det/getihub ke andar dono fact.csv and baki csv toh gtihub take select kar
12. BAS IMPORT SCHEMA NONE
13. CLICK OKAY
14. SETTTING MEIN HI FIELD LIST
15. DROP DOWN M CHILD ITEMS  SELECT TOH PURA FOLDER DIKHA DEGA AND CHATGPT KARKE DEKH
16. CLICK DEBUG
17. FIR OUTPUT MEIN GET METDATA KE AAGE -> AISE EK MARK SYMBOL CLICK OUTPUT DIKHA DEGA
18. sAVE BY CLICKING PUBLISH ALL

# hOW TO COPY FILE ON IF CONDITION,  For each 
SO NOW TAKE KI DET FOLDER MEIN DO CSV ANF JO FILE FACT SE SATRT USKO REPORTING CONTAINER M DALNA YA KUCH TOH 

1. for loop uss folder ki har file pe iterate and if check kya uska name target ke equal hai ki ni
2. ab upar se pehel meta data kar same then yaha aa
3. YAHA PE DEKH IMAGE MEIN ✔️ ❎ aise mark a) isme sabse upar wale ka means on script then tick measn on sucess cross mein on failure and last wala on failure           <img width="269" height="139" alt="image" src="https://github.com/user-attachments/assets/914c80ba-4f84-4b72-8eed-db4d12fad20c" />
4. activites mein search for each drag drop
5. get metadata ka tivk green wala le and foreach pe jod de
6. for each meta data ke child item pe as vo array hai <img width="508" height="199" alt="image" src="https://github.com/user-attachments/assets/4a344f4b-c39a-474f-a088-db41fe06ff8b" />
7. now foreach wale box click
8. setting m ja
9. items vaha pe textbox m click
10. add dynamic item
11. yaha pe nich meta data ke diff output toh tu get metadata activity output jjo pura output upar wala tujhe sirf childitems toh bas aage likh de ya activity outputs m se chun le <img width="625" height="587" alt="image" src="https://github.com/user-attachments/assets/0114ba03-9090-4e4a-ac30-d33129da070e" />
12. now got to activites jo setting ke baju wala not main
13. click pencil button
14. a new canvas open ye for each ke andar aa gaye hum
15. left side wale activites m search if drag drop here
16. if box pe click
17. activites pe ja expression ke text box m then add dynamic wale option pe 
18. @item() ye hume for loop ke item ka acess dega
19. yaha aaage fnctions vaha tu sare functions dekh sakta teen dots pe click karna 
20. video 3hour 56 min pe dekh le revise
21. @items.name se tu select kar sakta
22. @or(
    and(
        endsWith(toLower(item().name), '.csv'),
        contains(toLower(item().name), 'fact')
    ),
    startsWith(toLower(item().name), 'fact')
) ye use kar sakta ya tu chagpt ko code likhwa sakta and dynamic code ya function ke andar jaake alag alag code likh sakta ye prompt maine diya tha 
```prompt
so main data factory azure pe kaam maine ek pipline jisme metadata aata and pich metadata se childotems for each ke andar aata then for each ke andar aisa ky likhu ki koi bhi csv file no case imp fast se start toh vo select
ends with and sun csv se and and ek aur condition ki file name mein fact aanaya chaiye
````
23. yaha pe true ke aage pencil bani hai uspe click ki if true toh kya <img width="574" height="433" alt="image" src="https://github.com/user-attachments/assets/b0dd7089-b7a1-41fd-8ad7-7e2a4ede1fb1" />
24. then copy ko activites m search drag drop t src m ja
25. file path select jaha pe sari files sirf vahi tak filename mat dena
26. advanced pe click kar
27. open this dataset click
28. vaha pe parameters usme p_file_name de de
29. go to connections
30. file path m ja and filename wale box m add dynamic select
31. vaha pe p_file_name ayega click there ab ye ek parameter hai
32. vapis piche copy data source mein ja vaha pe dataset properties
33. yaha p_file_name aa jayega
34. value pe cick vaha pe @item().name ye bata ki iss file ki value vo jo if ke true ke baad aegi
35.  go to sink
36.  yaha pe jo naya container report vo select sirf folder tak filename empty
37.  advanced
38.  parameters m ja ek pfiledest de
39.  connection m ja vaha pe vaha file path m add dynamic se pfiledest chun
40.  then dataset properties m pfiledest ke aage @item().name so ab 
41. ab aisa kuch
42. <img width="752" height="401" alt="image" src="https://github.com/user-attachments/assets/e695c809-f822-4cba-b509-37fee52acc5f" />
43. isme tu for each m activities ke andar pencil pe click toh if loop dikhega and all
44. vidoe 4 hour ke aage piche dekh le
45. sun maine dynamic m kuch cheez try toh ye chat padh liyo
46. https://chatgpt.com/share/6b33de06-06f4-83e8-bf24-534899ebec86


# Data flows 
Upar wali pipline ke aage hi chalenge 
jab upar for each metadata se report data m fact wala data daal dega then ye





