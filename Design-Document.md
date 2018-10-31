# Task 3 (and on) Design Document
## 1. Requirements
### 1.1. User Requirements
As copied from the task's requirement:
> Adapt your app so it 'phones home' regularly, sending the phone's current GPS location 'home'. At the same time, a service hosted on your server that receives the data and writes it to a file or a database. Your server should be able to handle multiple clients. When sending a message to the server, the phone identifies itself to the server. Note that the description left much vague like: where is home? What happens if 'home' is not reachable? Again, what format should the data be saved in? How often is "regularly"? How does the phone identify itself to the server?

### 1.2. Functional requirement
The app will be able to provide a simple authentication (most likely with email and password) and print the current location on the maps. There will be an option to set the current location as 'home'. The 'home' location will be saved in the server and can be called as needed.

#### Additional (Optional) Function
* Reset password
* Remove current 'home' location marker
* Log out

## 2. Architectural Design
### 2.1 Diagrams
Task 3 Sequence Diagram:
![Task 3 sequence diagram](https://i.imgur.com/njeAWkE.png)

Task 3 Use Case Diagram:
![Task 3 use case diagram](https://i.imgur.com/a/xr3O9JX.png)

## 3. Interface Design
### 3.1. Prototype
There will be at least 4 activities involved in this app. Those are:
1. Main Activity

  Where user can choose whether to login or sign up. Shown only once during session.
  
  ![alt text](https://i.imgur.com/3rMy8nB.png "Main activity") 

2. Login activity

  ![alt text](https://i.imgur.com/opi1pal.png "Login activity") 

3. Sign up activity

  ![alt text](https://i.imgur.com/FC1cIX3.png "Signup activity") 

4. Maps activity 

  Where most mapping function (add 'home' marker, go to marker, delete marker) happen.

  ![alt text](https://i.imgur.com/t3Fbs4N.png "Maps activity")

([Prototype demo can be found here](https://pr.to/HWCRSM/))

### 3.2 Design Specifications
#### Colors
* Primary color: #330867
* Accent/Secondary color: #30cfd0
* Black overlay: #000000 with 20% opacity or rgba(0,0,0,50)
* White overlay: #ffffff with 20% opacity or rgba(255,255,255,50)

### Opacity 
All overlaying colors should have opacity of 20% or alpha of 50.

### Font
Font used is Montserrat 500 for Android and Helvetica (maybe?) for iOS.

### Corner radius
All rounded corner objects should have radius of 14dp.