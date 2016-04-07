0. Please make sure you are using latest Unity beta (current 5.4.b11) since majority of functionality depends on newest features that are added/changed in unity all the time.
1. If you receive errors after importing, select the USS folder and reimport.
2. If you see this picture on scriptable objects, its probably because you cloned the project inside another project, which caused unity to overwrite GUID of scriptable objects, losing the link to root class, which as a consequence will kill the data in SO's, **DONT CLONE IT INSIDE YOUR PROJECT, COPY THE FOLDER INSTEAD**
![](http://i.imgur.com/KDiyGTR.png)
On scriptable objects. If you do, please manually select proper Types for them, 
why exactly this happens is a mystery to me.