# Get the Parquet files into staging layer from landing zone

## Pipeline from landing to staging 

create a new pipeline (pl_stg_processing_nyctaxi)

<img width="151" alt="image" src="https://github.com/user-attachments/assets/6f6e38c6-9562-4af5-8cef-07527f33a83f">

Goto -> Pipeline Activity -> add -> copy data Activity 

Goto -> General -> Rename it to -> Copy to staging 

then Go to Source tab of the activity -> and inside connections select your Lakehouse (Project Lakehouse)  

<img width="232" alt="image" src="https://github.com/user-attachments/assets/68010513-2a3f-4e1a-a363-635dfe4ca492">

and the Select Root option & Cheque Files and then goto file path and enter your file path and filename with its file extensions as shown below 
<img width="637" alt="image" src="https://github.com/user-attachments/assets/ad8796b3-6139-401e-a9eb-6a4c8388956c">

I have selected only one file 2024-01 only rest of the files i want to upload with an automated process through via pipeline 

Now Go to -> File format -> select your file type = Parquete

now i want to automate the uploading process 
Goto - file path and and instead of file name click below on **Add Dynamic content **
<img width="433" alt="image" src="https://github.com/user-attachments/assets/13306b4f-8878-47b6-8762-c01ecd1f6e9d">

 A new window will appear click on Variable and then click on (+) icon to add a variable
 
<img width="463" alt="image" src="https://github.com/user-attachments/assets/8bd5633b-cfcd-4db9-8e63-822a6d6be4f4">

Add a variable v_date of type string 

<img width="188" alt="image" src="https://github.com/user-attachments/assets/90c6bf7f-7164-4f63-b2da-048f170093fa">

now go to functions inside string functions select concat and then do this-> @concat(yellow_tripdata_,variables('v_date'),'parquet') (Here in this code i am concatenating the file name with year and month they have (V_date variable will store the date part)) 

<img width="218" alt="image" src="https://github.com/user-attachments/assets/1ec8b327-0522-42ee-b638-8bf76a2e0ad0">

Now set the destination for the activity which your project warehouse 
goto -> Table->  write your schema name (stg) and table name = nyctaxi_yellow 

Now unselect the copy activity 

Go to variables option in below provide v_date a default value 2024-01 (This will be starting date)

<img width="251" alt="image" src="https://github.com/user-attachments/assets/96198bc8-43b3-4c8e-9f33-c341b6bf1496">

now validate the activity the (Save + run)

Now if you go back to to you warehouse you will see a table there 

<img width="721" alt="image" src="https://github.com/user-attachments/assets/a726ed76-39f8-4755-bab3-c1904dc6e716">







