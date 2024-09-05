Now we will have to  an Create orchestration pipeline to run and invoke other pipelines which we created before 

Create a Pipeline name = pl_orchestrate_nyctaxi

add 2 **Invoke Activity ** in the pipeline one for the 

1- pl_stg_processing_nyctaxi pipeline 
2- pl-pres_processing_nyctaxi pipeline 

Apply following  properties to each activity then save and run 

<img width="728" alt="image" src="https://github.com/user-attachments/assets/385df9a4-7403-4f2e-86f8-c1972af3d91e">

<img width="733" alt="image" src="https://github.com/user-attachments/assets/56f40ab1-baec-48b2-8b32-5a4aa6225e68">

<img width="692" alt="image" src="https://github.com/user-attachments/assets/52752cbe-ab2a-4fd3-a7b6-12299573d4b9">

<img width="817" alt="image" src="https://github.com/user-attachments/assets/6fe46884-0891-4306-8fbe-f68118e1c175">

so once you save and run this pipeline your all the previously created pipelines will run and the transformed data will be loaded in their respective tables. 

The end 


