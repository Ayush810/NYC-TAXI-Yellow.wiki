Welcome to the NYC-TAXI-Yellow 

Create Pipeline to bring the data from the landing Zone to Staging (Pipeline name = pl_stg_lookup)

<img width="130" alt="image" src="https://github.com/user-attachments/assets/f726a4fc-7221-4151-9bf3-d640aa96a7ed">

Once the pipeline created Click on -> Add Pipeline Activity -> and Select Copy Data Activity

<img width="244" alt="image" src="https://github.com/user-attachments/assets/9c839bf4-1eb6-4929-9e76-832ae3b05d99">

Now an activity will be created in your pipeline 
Go to General -> Rename the activity as (Copy Lookup Table)

<img width="272" alt="image" src="https://github.com/user-attachments/assets/b519035f-618e-4814-b3ef-3cf8268892ce">

Now go to **Source** and inside **connection** select your Lakehouse (Project Lakehouse)

<img width="440" alt="image" src="https://github.com/user-attachments/assets/66677873-7b5a-40c8-9641-748ce67b2e6b">

Now GO TO **Root ** --> and cheque the Files option
Go To filepath and Browse and select your file 

<img width="849" alt="image" src="https://github.com/user-attachments/assets/e917d342-468d-4581-ae04-37a16d341a43">

Go to File format - > Select Delimeted Text

Now Go To- Destination -> Inside Connections Select your Warehouse where you want to put that data in my case i am putting it into project warehouse

<img width="505" alt="image" src="https://github.com/user-attachments/assets/2328f8e6-f03a-4f5e-bda1-d7cf0322a4ca">

And in **Table options** select Auto create Table

just below that go to - Table - > Write schema Name - stg & Table name - taxi_zone_lookup

Validate the Activity once you are done with it and then (save + Run) the Activity 


