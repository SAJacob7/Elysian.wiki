# Team Meeting 10.29
**_Date_:** October 29, 2025 <br />
**_Time_:** 9:30-12:00 PM <br />
**_Location_:** Discord Meeting <br />
**_Objective_:** Start Sprint 2 tasks. <br />
**_Team Members Present_:** Anna, Kusuma, Nikka, Nimra, Sophia <br />

**_Individual Contributions_:** <br />

* Anna:
  * Tickets Worked On: https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/30
  * Worked on updating the UI for the Profile Setup page to make sure that it matched Figma and the theme for the rest of the pages.
  * Estimated Person-Hours: <b> 3 hours
  * Actual Person-Hours: <b> 3 hours
* Kusuma: 
  * Tickets Worked On: https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/31
https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/22
  * Work with Nimra and Sophia to research about how to implement the machine learning recommendation engine into a mobile APP. We looked into TensorFlow and Kaggle databases. We also researched about the implementation with our expo go app and firebase.
  * Estimated Person-Hours:<b> 4 hours
  * Actual Person-Hours:<b> 4 hours
* Nikka:
  * Tickets Worked On: https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/27
  * Created the Navigation Bar component, linked the Home and Profile screens, and connected the vector icons. 
  * Estimated Person-Hours:<b> 3 hours 
  * Actual Person-Hours:<b> 3 hours 
* Nimra: 
  * Tickets Worked On: https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/31
https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/22
  * Collaborated with Kusuma and Sophia and researched how to build and integrate a recommendation engine into a mobile app(like ours) using TensorFlow Recommenders and Firebase. Focus was on understanding how to store and query user data( + some data we will be fetching from Kaggle) in Firestore, retrieve it for training in TensorFlow, and finally to design an implementation plan for connecting the trained model to our app’s backend.
  * Estimated Person-Hours:<b> 5 hours
  * Actual Person-Hours:<b> 4 hours
* Sophia: 
  * Tickets Worked On: https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/31, https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/22
  * Worked with Kusuma and Nimra to finalize a plan for how to create and integrate the AI recommendation model into the app. Needed to figure out components like querying the data, storing it, training the model, finding a dataset, and more. Also, needed to research into free tiers for all the tools that get used.
  * Estimated Person-Hours:<b> 4 hours
  * Actual Person-Hours:<b> 4 hours
<br/>

**_Tickets Worked On_:** <br />
* https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/31
* https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/22
* https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/27

**_Follow-Up Actions_:** Continue working on Sprint 2.  <br />

# Team Meeting 11.01
**_Date_:** November 1, 2025 <br />
**_Time_:** 3:00-5:30 PM <br />
**_Location_:** Discord Meeting <br />
**_Objective_:** Start Sprint 2 tasks. <br />
**_Team Members Present_:** Anna, Kusuma, Nikka, Nimra, Sophia <br />

**_Individual Contributions_:** <br />

* Anna:
  * Tickets Worked On:
  * 
  * Estimated Person-Hours: <b> 
  * Actual Person-Hours: <b> 
* Kusuma: 
  * Tickets Worked On: 
  * 
  * Estimated Person-Hours:<b> 
  * Actual Person-Hours:<b>
* Nikka:
  * Tickets Worked On: https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/23, https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/25
  * Did research on how to create and integrate the model, attempting multiple times with my group members. I also work on Sprint 2 documentation and created the Sprint 3 requirements in Github. 
  * Estimated Person-Hours:<b> 5 hours 
  * Actual Person-Hours:<b> 5 hours
* Nimra: 
  * Tickets Worked On: 
  *
  * Estimated Person-Hours:<b>
  * Actual Person-Hours:<b> 
* Sophia: 
  * Tickets Worked On: https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/23, https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/25, https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/26, https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/36, https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/37
  * I worked on creating the model for our app and then creating the backend, hosting it on Render, and integrating all of these components and the UI into the app. I also created a documentation report of how the model and app works. To integrate the .tflite model into our app, I had to create a backend. The backend consists of app.py and it will load the .tflite model and create a /recommend route. This function essentially will take in a vectored feature input (the user data) and ensure that the input is safe for the model to take in. Then, it will run the model on this test data, and receive an output of top 3 recommendations from the model. From there, it will return a JSON string of these recommendations. I also needed to host our backend so that it can actually run in the mobile app. We chose Render, since it had a free tier. First, I connected our GitHub repo (specifically the elysian_backend folder) to Render, and deployed the backend.
 
  * Estimated Person-Hours:<b> 8
  * Actual Person-Hours:<b> 10
<br/>

**_Tickets Worked On_:** <br />
* https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/23
* https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/25
* https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/26
* https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/36
* https://github.com/SAJacob7/Capstone_Team_Generated_Group30_Project/issues/37

**_Follow-Up Actions_:** Continue working on Sprint 2. <br />