Now we have to bring data from staging to presentation so to that we will use dataflows to get the data from staging schema and we will perform transform operations on the data and then drop it to presentation schema DBO 

but before this we need to create a table in the presentation dbo schema 

use this code to create table 

CREATE TABLE dbo.nyctaxi_yellow
(
	vendor varchar(50),
	tpep_pickup_datetime date,
	tpep_dropoff_datetime date,
	pu_borough varchar(100),
	pu_zone varchar(100),
	do_borough varchar(100),
	do_zone varchar(100),
	payment_method varchar(50),
	passenger_count int,
	trip_distance FLOAT,
	total_amount FLOAT
);