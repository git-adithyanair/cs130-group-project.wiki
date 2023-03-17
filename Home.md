
# GoodGrocer
Adithya Nair (605399973), Yili Liu (205376049), Angela Hu (105401638), Bryan Luo (605303956), Roshni Rao (005394742)\
UCLA CS 130 Winter 2023

***


## Installation Process 
### Frontend
```
git clone git@github.com:git-adithyanair/cs130-group-project.git
cd cs130-group-project/frontend/GoodGrocer
npm install --force
```
To run the frontend through expo: 
```
npm start
```
Then, follow the instructions in the terminal to open the app.\
If you have a simulator installed, type in 'i' to the terminal to open the app on an iOS simulator.\
Otherwise, download the [expo app](https://apps.apple.com/us/app/expo-go/id982107779) and scan to QR code in the simulator to run it.
\

\
_Note:_ The app was built and tested for the iOS platform so it may not perform the same on Android. It is recommended to only run the frontend on an iOS operating system. 

### Backend (optional)
The server is already deployed at http://api.good-grocer.click and deploys every time the backend folder in this repository is updated on the main branch so there is no need to manually deploy after running the frontend. However, if you want to run the server locally:\
**Prerequisites:**
1. Have Docker installed and running
2. Have Golang installed

**Then:**
```
cd cs130-group-project/backend
make devup
```
This will start the server at `http://localhost:8080`.

To quit the server, use Ctrl-C and then run `make devdown`. Running this make command ensures that docker removes the image created during the make devup. 





***


## User Manual
### Authentication Flow
When a user first opens our application, they should see the **Landing** screen.\
From the landing screen, the user can choose to either login if they already have an account or sign up for a new account. 
- The login button takes the user to the **Login** screen where they can enter their email and password to login. 
- The signup button takes the user to the **Register Pt.1** screen. Here, the user needs to fill out their information such as their email, phone number where they will receive text notifications, password, and name. 
  - After the user clicks continue, the **Register Pt.2** screen is shown. Here, the user can type in and search for their address, which will return a well-formatted version of their address as found through the Google Maps API. The user also has the option to upload a profile picture by tapping **`Click here to add profile picture...`**. This will take the user to their camera roll or allow them to take a picture through their camera. 

 
| Landing Screen | Login | Register Pt.1 | Register Pt.2 |
|----------------|-------|---------------|---------------|
|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-13 at 11 26 01](https://user-images.githubusercontent.com/67290949/224795812-22b3f260-4b60-4f29-8ec4-e3858b6d3c44.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-13 at 11 29 13](https://user-images.githubusercontent.com/67290949/224796189-72ec2bef-96e0-4304-81ee-52a316c09911.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-13 at 11 32 07](https://user-images.githubusercontent.com/67290949/224797055-1bbfb574-b171-4501-b382-01aa6aa53901.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-13 at 11 32 35](https://user-images.githubusercontent.com/67290949/224797192-c774d4b3-f334-4712-9503-2415d0c458d3.png)|

### Your Communities Tab
Once the user logins or registers, they will be directed to the Your Communities tab. This is the main area in the app where a user can create communities, join communities, view requests in your communities, create requests, and create errands.
#### Your Communities Screen
This is the default screen for the tab that displays all of the communities a user is a part of. A user can click into the communities to see all requests in the community and create their own request for the community. The user also has the option to join or create a community from this screen. 
#### Join Community
Here, the user can search for communities by name and join any community within the app. Each community shows the distance from the community's center to the user's home address so that the user can join communities within a distance of them. 
#### Create Community
In this screen, a user has the ability to create their own community that their friends can later join. In order to do so, they need to provide a name for the community, a range in which grocery stores can be chosen, and a center address for the community. From this information, we use the Google Maps API to gather all stores that are in the range of the community. The user is then able to select which stores they want to include in their community that users can make requests from. 
| Your Communities Screen - No Communities | Your Communities Screen - Default | Join Community | Create Community |
|------------------------------------------|-----------------------------------|------------------------------------------|-----------------------------------|
|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-13 at 11 46 57](https://user-images.githubusercontent.com/67290949/224800160-0b04e038-f935-4018-9891-5168b772d667.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-13 at 11 46 15](https://user-images.githubusercontent.com/67290949/224800219-2f792c55-ce98-4704-8955-a2c4d608c98a.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-13 at 11 49 22](https://user-images.githubusercontent.com/67290949/224800935-87f63441-aa17-42a4-8891-0e7e1f81b79e.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-13 at 11 50 17](https://user-images.githubusercontent.com/67290949/224800974-df28febc-b294-40f7-a169-6379e8f336e2.png)| 
#### Community Requests 
Once you click on a community on the [Your Communities](#your-communities-screen) screen, the **Community Requests** screen gets shown. Here, a user can: 
1. Create a request for the community by clicking the '+' button, taking you to the request creation flow
2. Click on requests to view **Request details** screen (all of the items of the request and their details including name, quantity, quantity type, image (if any), preferred brand (if any), and extra notes (if any)) 
3. Click on the '+' buttons on the requests to start an errand with the **Create Errand** Button. 


| Community Requests                       | Community Requests - Create Errand       |  Request Details                         | 
|------------------------------------------|------------------------------------------|------------------------------------------|
| ![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-12 at 22 02 23](https://user-images.githubusercontent.com/67290949/225459376-cf5d178a-c2a8-4c01-a723-27330a6e4fff.png)| <img alt="image" src="https://user-images.githubusercontent.com/67290949/225459626-cf2409e5-caf7-4563-bd22-046b6915b24c.png">| ![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-12 at 22 13 57](https://user-images.githubusercontent.com/67290949/225459426-4d1a0134-823f-4f24-b283-9df44fc71bb8.png)|

### Request Creation
Request creation can be accessed through the '+' button on the top right corner of the [Community Requests](#community-requests) screen. The request creation flow consists of 3 screens.
1. The **Pick Store** screen is where the user selects which store in the community they want to make their request at if they want to specify a store. 
2. After a store is chosen, the **Create Request** screen is shown. Here, a user can click on **Add Item** to add an item to the request. This will bring up a modal where the user can specify details about their item. After the user finishes adding items, they can finish the request by clicking **Complete your Order**. 
3. After completing the order, the **Order Complete** screen is shown. This is a confirmation that the order is completed and contains a button to direct the user back to the home screen ([Your Communities Screen](#your-communities-screen)) for the [Your Communities Tab](#your-communities-tab).

| Pick Store | Create Request | Create Request - Item Modal | Order Complete |
|------------------------------------------|-----------------------------------|------------------------------------------|-----------------------------------|
|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 16 32 46](https://user-images.githubusercontent.com/67290949/225467051-5a24779c-2f4b-4ad7-8b55-face7c8fb518.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 16 35 34](https://user-images.githubusercontent.com/67290949/225467075-0999fa26-9ac0-42fa-8649-9c13893861ec.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 16 33 39](https://user-images.githubusercontent.com/67290949/225467095-7771db72-4d68-4895-8b88-0a016353c7d0.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 16 33 50](https://user-images.githubusercontent.com/67290949/225467117-2a5a9485-2b2d-4e2c-a45e-efa5424e4f41.png)|

### Active Errand Tab 
Once a user clicks the **Create Errand** button from the [Community Requests Screen](#community-requests), they automatically are navigated to the Active Errand Tab. You can also access the active errand bar by clicking on the tab to the right with a shopping cart icon.\
The Active Errand Tab houses a user's active errand. Here, the user can view the requests in their errand as they shop and mark each item as found/not found. 
#### Active Errand Screen
This screen shows the requests in the active errand. 
- If there is no active errand, there will be no requests shown.
- If there is an active errand, the user can see all requests and click on requests to see item details. 
- Once all requests are complete (each item in each request is marked with either found or not found), the user can complete their errand from this screen as well. 

#### Active Request Details Screen
This screen shows all details of the requests in your active errand. 
- Clicking on the store will bring you to your maps app to guide you to the store. 
- The shopper needs to mark all of their items as either found or not found in order for the request to be complete which can be done on this screen. 
- Once all items are marked as found/not found, the store address is replaced with the user's home address so that the shopper can give the requester their items. 

| Active Errand - No Errand | Active Errand | Active Errand - All Requests Complete | Active Request Details - Default | Active Request Details - All Items Found/Not Found |
|------------------------------------------|-----------------------------------|------------------------------------------|-----------------------------------|-----------------------------------|
|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 16 42 16](https://user-images.githubusercontent.com/67290949/225469601-4bd77ce8-d2df-46c4-ace9-af3e674f060d.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 16 48 23](https://user-images.githubusercontent.com/67290949/225469615-ebb69a62-047e-4cd8-b653-e8dc50a36be6.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 16 49 25](https://user-images.githubusercontent.com/67290949/225469643-14298b2b-a634-41cf-854e-184f3d5d6e7b.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 16 49 04](https://user-images.githubusercontent.com/67290949/225469715-141a3d2b-e1ed-42d0-ab1d-5785ad961dee.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 16 49 14](https://user-images.githubusercontent.com/67290949/225469737-4e622746-8ecf-4054-a330-cf3591716c38.png)|

### User Profile Tab
Here, the user can edit details about themselves, view their current/past requests, [join](#join-community)/[create](#create-community) a community, or sign out. The sign out button takes the user to the [Landing Screen](#authentication-flow). 

#### My Requests Screen
All of a user's requests are shown in this screen, separated by tab into pending, in progress, and complete. Clicking on a request also shows the [Request Details](#community-requests) screen. 

#### Change Address, Change Name, Change Profile Picture 
In these screens, a user can edit their personal information that is shown to others on the app. 
| User Profile | My Requests | Change Address | Change Name | Change Profile Picture |
|------------------------------------------|-----------------------------------|------------------------------------------|-----------------------------------|-----------------------------------|
|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 16 58 17](https://user-images.githubusercontent.com/67290949/225474205-540f12da-f2a2-4a77-b15a-2bf8e8de8d82.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 17 01 42](https://user-images.githubusercontent.com/67290949/225474316-cf2e09df-ad91-4318-8069-7ef42f2b662d.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 16 58 50](https://user-images.githubusercontent.com/67290949/225474264-6678aa41-cd11-48a9-9ef3-bf6b52cc3427.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 16 59 11](https://user-images.githubusercontent.com/67290949/225474430-6df2bb84-e26b-40ec-9d41-d57669de7c9e.png)|![Simulator Screen Shot - iPhone 14 Pro Max - 2023-03-15 at 16 59 20](https://user-images.githubusercontent.com/67290949/225474530-aea7fab5-6362-4acd-8558-f825b11a56c3.png)| 