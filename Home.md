
# GoodGrocer
Adithya Nair (605399973), Yili Liu (205376049), Angela Hu (105401638), Bryan Luo (605303956), Roshni Rao (005394742)\
UCLA CS 130 Winter 2023

## Installation Process 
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
Once you click on a community on the **Your Communities** screen, the **Community Requests** screen gets shown. Here, a user can: 
1. Create a request for the community by clicking the '+' button, taking you to the request creation flow
2. Click on requests to view **Request details** (all of the items of the request and their details) 
3. Click on the '+' buttons on the requests to start and errand. 
