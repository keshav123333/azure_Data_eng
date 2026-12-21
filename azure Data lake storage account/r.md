# how to crete 
- resource gp m ja jisse resource gp ka chaiye
- search storage account  click microsft storage account then
- create pe click then
- storage name give
- primary service azure blob storge and data lake storage
- redundancy : lrs
- enable hierchical namespace
- acess tier : hot
- public kar dena baaki cheez bhi padha sakta hai
- then create

# now how to use view resource 
same resource gp m jaake mil jayega 
- left side m data storage option milega usko expandtoh ye option milenge 
1. containers : this is datalake, File sharing : isme vo file rakh sakta jo tu baaki ke sath share kar sakta hai tu ime jo dalega vo same time baakiyon ko bhi dikh jayega so same storage se sab acess , queue : ye streaming ke duran ya ingenral msg hold then aage ek ek karke deta , tables : semi structured data ke sath use kar sakta

# use containers 
- click containers left side se jab tu storage wale m aa jayega upar wale ko follow
- data storage expand
- click containers
- click add container
- ab iske andar add directory for adding folder and upload bhi

# How to use tables
- left side same jagah jaha data storage expand
- click tables
- + table click give name 
- bas add ho gayi
- now left side storage browser click
- yaha table click
- click your table name abv given
- here u see partition key for every partition row key is unique so means if parition is food then in that food category partition row key if primary id 1 2 3 non repeting
- aise dusre partiton cloth toh isme bhi 1 2 3 ho sakte bas same partiton m same rowkey ni hogi
- and no sql toh zaruri ni ek proper format niche dekh kahi pe
- <img width="887" height="263" alt="image" src="https://github.com/user-attachments/assets/ff36e8c2-345a-460f-bc81-edf9b31b2c08" />
