Hi , I have built this project with .net core web api on .net 8, with use of couple of controllers one for file onboarding another for getting data related to below requirements 

Revenue Calculations:

    Total Revenue:(For a date range)
    Total Revenue by Product: (For a date range)
    Total Revenue by Category:(For a date range)
    Total Revenue by Region: (For a date range)


How i bulit this project and my vision of this..

The file will be onboarded into the system either by placing it in the sharepath or user onboards it into the system via UI. Based on my experience i will use microsoft OLEDB to convert these excel file into objects for processing. Then I will map the external attribute into a internal model for processing this removes any unwant objects been injected in to system. Now I will use datamapping table to verify the datatype , any regrex needed to be verified, mandatory feild or not kind of thing for the known attributes that the system going to process. aftr this verification only data is allowed to inject into the database.

Regarding data retrival of revenue I bulit it on REST API as well as followed solid principle to my knowledge.

Based on my observation it is mandatory to have foreign Key relation while builting this DB scheme because order should not me placed without proper product & customer. but products and customer and work indepently. 
I have provided the Databse design below  
<img width="1087" height="597" alt="image" src="https://github.com/user-attachments/assets/f1299ef4-d8a9-4530-9bb4-9b67015a3c8d" />
