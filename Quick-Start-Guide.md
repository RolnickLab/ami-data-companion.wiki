# Create a new project
1. At the bottom of the project page, click the “Register new project” button.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/2d39cf20-a855-41c6-ab38-64dab7fdbdcd)

2. Add the information for the new project, Name, Description and Cover Image, and save.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/c9a24a45-3429-41f4-acf3-6214d843086f)

# Add project storage
**_Optional:_** If you would like to link the ADC with an external cloud server to pull out your images from there.  

1. Go your project’s main page. At the bottom of the page there is a menu with several options, click the “Storage” tab.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/219dfd6f-e2fa-4589-bdda-51242d0a7d7a)

2. Click “Register a new storage”.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/b96063ba-6441-4cf3-a009-3f25370329fd)

3. Add the credentials for your external server and the bucket name. If you don’t have a “Public Base URL” you can leave that empty.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/418e5624-6e04-4206-8571-fc9ca2729371)  

# Add deployments
1. Go your project’s main page and click on on the “Deployments” tab.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/78b088b4-0eb4-446f-95a2-9cb0dfb3f726)

2. Scroll down to the bottom of the page and click “Register new deployment”.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/bd3ba36c-db60-4b10-996f-978e00e086d6)

3. Each deployment represents a system in a particular location.  
    - Provide a name and desctiption for the deployment.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/6cee8c4b-7219-4d71-8299-80f9bf117666)
  
    - And a Location (latitude and longitude).  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/5c4e114e-a91f-4e70-b13c-4eeeefb9931a)
  
    - Finally, you can link the deployment to your data store or external cloud. For that, you need to select the correct “Data source”, click “Sync” and then add the “Sub-Directory in Data Source” which is the bucket and the key where the data is stored.  
_**Note:**_ If you haven’t registered your external storage space in the project you will need to do that (section “Add project storage”). However, you can create the deployment and add the images data source later.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/3d24b3fe-d0a0-4a99-a536-ea2457a7e34b)
  
4. Save.  

# Process images
1. First, you need to create a collection of the images that you wish to process. Go the project’s main page and click the “Collections” tab.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/8f8f093f-cd3c-4fc1-890b-783cf955d4f7)

2. Add a new collection.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/cfc4f735-36c5-45d4-8494-c65490e60799)

3. Fill the information and save.   
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/18454574-8328-4af9-beb6-9e61271764fb)  

**_Notes:_**
The suggestion is to create one collection for each week of data collected.  
  
The strategy the MILA team have been using is an "in-fill" method. I make 3 collections:  
* Late-night 10 minute intervals (min hour: 2, max hour: 6).  
* 1 hour intervals across all nights.  
* Everything else (or 10 minute intervals across all nights).  
  
This way you get a good cross section of a lot of moths from all nights & all deployments pretty quickly, without waiting to process the majority of images which are blank. Then the "everything else" job process all of the remaining images over the next week or hours. The jobs filter out images that have already been processed by the same pipeline before they add them to their queue.  
  
4. Once, the collection is created click “Populate”.  
  
5. Move to the “Status” tab.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/f809ffab-47d2-41d7-94f2-a74f56e8be71)
  
6. Register a new job.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/0cd18aac-31b5-42c0-bd79-e2958a784f8d)

7. Fill the job’s information. In the “Source images” field select the collection that you just created and in the "Pipeline" select the classification model that you would like to use, and save.  
![image](https://github.com/RolnickLab/ami-data-companion/assets/22771143/2e3d57d2-47d6-4024-a4d7-237917fe73c7)

8. Your images are now being processed, wait until the job is completed.  