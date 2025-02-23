### How to organize backend
Making a folder for each core feature, instead of making one folder for all of them. This allows everything to be more organized.

### App folder VS Backend folder
Backend has the code that allows the app to run. You can modify the settings in the backend folder (if needed). App contains the code that you write and modify.

### Roles/Tasks for each member
* Pamela: Creating models (Channel and Messaging)
* Brandon: Responsible for Serializers
* Wissem: Start API endpoint
* Soukayna: Finish handling authentication
* Frontend will look into real-time messaging

### Different API Endpoints
You only manipulate the _views.py_ and _urls.py_
* **List**
* Join
* Create (admin only) 
* Delete (admin only) 
* Message
* Leave

### What is a model?
It defines how a field will look like in your data. Once migrated, it will show up in the database. 