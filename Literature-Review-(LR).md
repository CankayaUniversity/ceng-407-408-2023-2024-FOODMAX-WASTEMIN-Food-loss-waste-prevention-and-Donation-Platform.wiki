## Abstract

**[EN]**

Food waste is a global crisis with far-reaching economic, environmental, and social consequences. Approximately one-third of worldwide food is wasted, resulting in substantial resource loss, environmental degradation, and food insecurity. Emerging as a response to this critical issue, the FOODFULL-WASTELESS platform utilizes mobile and web technologies to bridge the gap between food donors and recipients, facilitating the redistribution of surplus food to those in need. This comprehensive system employs machine learning, predictive analytics, and AI-driven insights to personalize food donations and reduce waste. This literature review explores the scope and consequences of food waste, introduces the FOODFULL-WASTELESS platform, and delves into its potential to address the complex challenges of food waste management.

**[TR]**

Gıda israfı, küresel bir kriz olup, ciddi ekonomik, çevresel ve sosyal sonuçlara yol açmaktadır. Dünya genelinde üretilen gıdanın yaklaşık üçte biri israf edilmektedir, bu da büyük kaynak kaybına, çevresel bozulmaya ve gıda güvensizliğine neden olmaktadır. Bu kritik soruna bir yanıt olarak ortaya çıkan FOODFULL-WASTELESS platformu, fazla gıda bağışçıları ile alıcılar arasındaki boşluğu kapatmak için mobil ve web teknolojilerini kullanarak, fazla gıdanın ihtiyaç sahiplerine yeniden dağıtılmasını kolaylaştırmaktadır. Bu kapsamlı sistem, makine öğrenimi, tahminsel analitikler ve yapay zeka destekli görüşler kullanarak gıda bağışlarını kişiselleştirmeyi ve israfı azaltmayı amaçlamaktadır. Bu literatür incelemesi, gıda israfının kapsamını ve sonuçlarını araştırırken, FOODFULL-WASTELESS platformunu tanıtarak, gıda israfı yönetiminin karmaşık zorluklarını ele almada potansiyelini incelemektedir.

## Introduction
Food waste is a mounting concern in a world grappling with the challenges of population growth, resource depletion, environmental sustainability, and food security. This review delves into the multifaceted problem of food waste, encompassing its environmental impact, financial repercussions, and societal consequences. It highlights that food waste is not confined to developed nations; emerging nations also face this issue. In response to this global crisis, FOODFULL-WASTELESS is introduced as a comprehensive platform that leverages modern technology to connect food donors and recipients. By personalizing food donations and reducing waste, this platform has the potential to address critical challenges in food waste management.

## Food Waste: A Global Challenge
According to the recent estimates of the Food and Agriculture Organization of United Nations (FAO), nearly 690 million people – which correspond to 8.9% of the world population – are hungry, close to 750 million are exposed to severe levels of food insecurity, and two billion people in the world do not have regular access to sufficient food (FAO, 2020). Nevertheless, over 1.3 billion tons of food are annually wasted at the global level (FAO, 2011). Apart from the social and ethical perspectives, food waste has strong consequences from the environmental point of view (Abeliotis et al., 2015; Ananno et al., 2021): the environmental impact of food waste is quantified as 8% of global greenhouse gas (GHG) emissions, 20% of freshwater consumption, and 30% of global agricultural land use (FAO, 2018, 2013). Furthermore, from the economic perspective, the value of food waste is quantified at over 1.000 billion dollars per year (FAO, 2014). Food waste is a crucial problem nowadays and, within the context of the circular economy, mitigating this problem is a priority (e.g., de Souza et al., 2021; Kumari et al., 2022; Mabe et al., 2022; Teigiserova et al., 2020).

Recently, several mobile apps that claim to contribute to the mitigation of the food waste problem in this sector (hereafter, apps against food waste) have been developed and are currently available to be downloaded and used by consumers (e.g., Hanson and Ahmadi, 2022). These apps are aimed at highlighting supermarkets, food shops, and restaurants where consumers can get the surplus food these businesses are unlikely to sell until the end of the day – which has a high chance to be thrown out – at lower prices than market ones.2 For instance, in Italy the app X3 is available since 2019 and counts for more than 10.000 shops where to pick up food. Each shop can make one or more food boxes available every day, whose content is hidden to potential consumers. Each box can be bought at around one-third of the original price of the food inside. Via the mobile app, consumers can become aware of the shops available to sell food boxes and buy one or more boxes. Then, users must pick up the box from the correspondent shop in a specific time range, indicated by the food shop. Similar apps are available in other countries. Several studies in the literature recognize these apps as a useful tool to mitigate food waste in the food service sector (e.g., Filimonau et al., 2020; Vo-Thanh et al., 2021). Furthermore, a recent paper by Apostolidis et al. (2021) highlights that apps against food waste can support sustainable value co-creation for consumers, calling for further research on these apps.[1]

## Top Papers
Bloom et al., (2010) - "Food losses in food service institutions: Examples from Sweden" (Food Service Technology, 10(4), 145-154): This paper explores food losses in food service institutions, providing real-world examples from Sweden. It sheds light on the challenges and sources of food waste within the food service sector, helping to identify opportunities for reducing waste.

Bajželj et al., (2014) - "Importance of food-demand management for climate mitigation" (Nature Climate Change, 4(10), 924-929): This study highlights the importance of managing food demand to mitigate climate change. It underscores the significant environmental impact of food waste, emphasizing the need to address the issue as part of broader climate change mitigation efforts.

Gustavsson et al., (2011) - "Global food losses and food waste: Extent, causes, and prevention" (FAO): This FAO report provides a comprehensive overview of global food losses and waste, detailing the extent of the problem, its root causes, and potential prevention strategies. It serves as a valuable reference for understanding the global scale of food waste and its economic and environmental implications.

Parfitt et al., (2010) - "Food waste within food supply chains: quantification and potential for change to 2050" (Philosophical Transactions of the Royal Society B: Biological Sciences, 365(1554), 3065-3081): This paper quantifies food waste within food supply chains and explores the potential for change in the coming decades. It provides insights into the various stages of the supply chain where food waste occurs and offers recommendations for reducing waste.

Food and Agriculture Organization (FAO), (2011) - "Global food losses and food waste – Extent, causes and prevention" (FAO): This FAO publication is a pivotal source of information on food losses and waste. It outlines the extent of the problem, its causes, and potential prevention measures. It has been a foundational reference for policymakers and organizations working to combat food waste.

These top papers have significantly contributed to the academic and practical understanding of food waste. They have played a crucial role in shaping the discourse and strategies for addressing this global challenge, making them essential references for anyone engaged in research or initiatives related to food waste reduction and management.

## Challenge Areas in DFS
Several challenges must be addressed when implementing FOODFULL-WASTELESS:
1. Logistics and Infrastructure: Efficient collection and distribution of surplus food require robust logistical support and infrastructure.
2. Food Safety: Ensuring the safety of donated food is critical to prevent health risks.
3. Behavioral Change: Encouraging consistent food donors and fostering responsible consumption habits among users is challenging.
4. Data Security: Safeguarding users' data and privacy is paramount in a digital platform.
5. Sustainability: Ensuring the long-term sustainability of the platform and its economic viability is essential.

## 1. Machine Learning
Machine learning (ML) is a field of study in artificial intelligence concerned with the development and study of statistical algorithms that can effectively generalize and thus perform tasks without explicit instructions.[2]

* Recommendation System:
ML algorithms can analyze user profiles, preferences, dietary restrictions, and past interactions to provide personalized food donation recommendations. This system helps donors and recipients find food items that match their needs and preferences.

* Matching Donors and Recipients:
ML can intelligently match food donors with recipients based on their preferences and location. By analyzing user behavior and donation history, the system can optimize the pairing of donors and recipients, ensuring efficient and relevant food distribution.

* Predictive Analytics for Food Availability:
ML models can analyze historical data and patterns to predict when surplus food is likely to be available. This enables better planning and allocation of resources, ensuring that donations are distributed effectively.

* Data Analytics for Trends and Patterns:
ML models can analyze historical data and patterns to predict when surplus food is likely to be available. This enables better planning and allocation of resources, ensuring that donations are distributed effectively.

* Food Safety and Expiration Date Monitoring:
ML algorithms can monitor and analyze the information provided by donors regarding food safety guidelines and expiration dates. This helps ensure that donated food is safe for consumption and that recipients receive accurate information.

* User Behavior Analysis:
ML can analyze user behavior on the platform to gain insights into how users interact with the system. This data can be used to improve the user experience and platform functionality.

* Notifications and Reminders:
ML can be used to optimize the timing and content of notifications and reminders. For example, ML can determine when to send notifications about new food donations, reservation confirmations, and pick-up reminders to maximize user engagement.

* Language Processing for Multilingual Support:
When offering multiple language options in the platform, natural language processing (NLP) techniques can be used to support multilingual communication and content.

* User Rating and Feedback Analysis:
ML can be applied to analyze user ratings and feedback on food providers and recipients. This can help maintain the quality and reputation of the platform.

* Volunteer Management:
ML can assist in volunteer management by optimizing volunteer assignments and schedules based on demand and availability.

* Administrative Insights and Analytics:
ML-driven analytics can provide administrators with insights and reports on food donations, utilization, user engagement, and system performance.

Overall, machine learning plays a crucial role in optimizing and automating various aspects of the food donation platform. By leveraging ML algorithms and data-driven insights, the platform can operate more efficiently, reduce food waste, and better serve both donors and recipients. It also contributes to the overarching goal of reducing hunger and food insecurity.

### Machine Learning Development Frameworks:
* TensorFlow: An open-source machine learning framework developed by Google for building and training ML models.
* Scikit-Learn: A machine learning library for Python that provides simple and efficient tools for data analysis and modeling.
* PyTorch: An open-source machine learning library developed by Facebook's AI Research lab, known for its flexibility and dynamic computation graph.

## 2. Web Programming
Web programming is the process of creating web pages. During this process, the programmer is in charge of shaping the site according to the demands and needs.[3] Web programming involves two parts. These are as follows:

### 2.1. Frontend Development
Frontend Development focuses on creating the user interface of a web application, ensuring it is visually appealing, responsive, and interactive. It uses HTML, CSS, and JavaScript to design the layout, appearance, and user experience.

### 2.2. Backend Development
Backend Development deals with the server-side logic of a web application. It manages data, ensures security, and handles scalability. Backend developers use server-side technologies like Node.js, Python, or Ruby on Rails to build the server architecture, create APIs, and implement business logic.

Both frontend and backend programming are essential for building a fully functional web application, with frontend concentrating on the user interface and user experience, while the backend handles data management, security, and server-side processes.

### Web Development Frameworks:
Frontend:

* React: A popular JavaScript library for building user interfaces. It's widely used for creating responsive and interactive web applications.
* Angular: A comprehensive framework for building web applications, known for its robust features and extensive toolset.
* Vue.js: A progressive JavaScript framework for building user interfaces, known for its simplicity and flexibility.

Backend: 
* Node.js: A server-side runtime environment for JavaScript. It's commonly used for building scalable and efficient backend services.
* Ruby on Rails: A framework for building web applications using the Ruby programming language. It emphasizes convention over configuration and rapid development.
* Django: A high-level Python web framework that promotes clean and pragmatic design for web applications

## 3. Mobile Development
Mobile development is the process of creating applications (apps) for mobile devices like smartphones and tablets. It involves designing user interfaces, coding, testing, and ongoing improvements. Mobile apps can be native (specific to a single platform) or hybrid (cross-platform compatible). Developers use frameworks and tools to streamline development. Apps can leverage device features and are distributed through app stores. Backend development supports app functionality. Security and ongoing updates are crucial, and marketing is essential for reaching the target audience. Mobile development is platform-specific, with iOS, Android, and Windows Mobile being the major platforms.

### Mobile Development Frameworks:
* React Native: A popular framework for building cross-platform mobile apps using JavaScript and React. It allows you to write code once and run it on both iOS and Android.

> The rest of the frameworks are as follows:
### Geolocation Frameworks (for handling geolocation data):
* Google Maps API: Provides mapping and location-based services.
* Mapbox: Offers custom map design, location search, and navigation features.

### Notification Frameworks (for managing user notifications):
* Firebase Cloud Messaging (FCM): Provides a scalable and reliable messaging platform for sending notifications to mobile and web applications.
* Pusher: A real-time notification and communication service for web and mobile apps.

### Authentication and Security Frameworks:
* Firebase Authentication: Offers user authentication services and security features.
* Auth0: A flexible identity platform that provides authentication and authorization for applications.

## 4. Recommendation System
Food rescue organizations act as a bridge between food donors and recipient organizations. Typically, donors like grocery stores and restaurants contact the Food Rescue organization when they intend to make a donation. After receiving the call, a Food Rescue dispatcher takes steps to match this donation with a non-profit organization serving low-resource communities. Once this matching process is completed, the dispatcher posts it on the Food Rescue organization's mobile app, making the food rescue process visible to volunteers. A volunteer, who has installed the Food Rescue organization's mobile app on their phone, will then receive a notification about the rescue. If they choose to accept it through the app, they will receive detailed information on where to pick up the donation and where to deliver it. The volunteer then sets out to complete the rescue mission. This process serves as a vital bridge between food donors and organizations in need, providing volunteers with an opportunity to make a meaningful contribution.

The process described above is the expected scenario in an ideal situation. However, in reality, there are times when rescue tasks remain unclaimed on the mobile application for extended periods. Food Rescue Organization (FRO) operators want to prevent this situation as much as possible, as each rescue has a specific deadline that depends on the nature of the donation and the working hours of both donors and recipient organizations. Unclaimed rescues can potentially deter donors and recipient organizations from participating in the program in the future. FROs employ two different approaches to address this issue. First, they send notifications to available volunteers to minimize the number of unclaimed rescues. Second, they may contact some regular volunteers individually to request assistance. Previous studies have focused on the second approach to find a solution to this problem. In contrast, our focus is on the first approach, aiming to identify the best group of volunteers to send direct notifications to.

### 4.1. Data
Developing a recommendation system requires both positive and negative labeled examples. Positive examples indicate when a specific volunteer (user) has requested a particular rescue mission, while negative examples represent instances where the same volunteers did not request a different rescue mission. These examples help train the recommendation system model to predict which rescue missions volunteers are likely to request. Positive examples contain real instances of rescues that volunteers have requested, while negative examples represent situations where the same volunteers did not request a specific rescue mission. These examples play a crucial role in teaching the model about volunteer behavior and are later used to provide recommendations for new rescue missions. Negative examples help in better understanding the relationship between rescue requests and volunteer actions. 

Most rescue missions are labeled as negative because they haven't been specifically requested by a particular volunteer. However, this may not always accurately reflect the reality. For example, a volunteer might not have requested a specific rescue mission because no one else did, rather than because they weren't willing to help. To address this issue, we employ the following methods when creating negative examples:

Firstly, the mobile application used by 412 Food Rescue notifies volunteers within a 5-mile radius when a rescue mission is initiated. If no one claims the mission within 15 minutes, all volunteers are informed. Consequently, if a mission goes unclaimed within this 15-minute window, we consider only those volunteers within that specific area who didn't decline notifications as negative examples.

Additionally, to reinforce our negative examples, we utilize another data source. Apart from mobile app notifications, 412 Food Rescue personnel occasionally make manual phone calls to specific volunteers to request assistance for a particular mission. This typically occurs when a mission has been available for over an hour without any takers. We obtained records of these phone calls from 412 Food Rescue and identified who didn't request missions during each call. If these volunteers still don't claim missions, we consider them as negative examples. Rejecting a phone call is a stronger indicator than ignoring a notification, so we have greater confidence in these negative examples.

### 4.2. Feature Engineering
Based on our extended collaboration with 412FR, we carefully identify a selected set of useful features that are relevant in the food rescue operation.

First, the experience of food rescue dispatcher indicates that if a volunteer has completed a rescue at or near a donor or recipient, they are more likely to do a rescue trip again in the neighborhood. As shown in Figure 2, we divide the Greater Pittsburgh Region into 16 cells. We evenly divide a central rectangular region into a 3 × 5 grid, and label them grid cells 0 through 14. Then, we label the entire map outside the rectangular region cell 15. The rationale is that in the outer suburbs there are fewer donors, recipients, and volunteers, and furthermore volunteers who in suburbs are more willing to do long-distance, i.e. inter-cell, rescue than volunteers in downtown. 

<figure>
    <img width="400" alt="image" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/10ecd4d1-0944-42f2-b435-ae7941ccce28">
  <figcaption>
  <p><strong>Figure 2:</strong> We divide the Pittsburgh area into 16 grid cells, with cells 0–14 covering downtown Pittsburgh and its neighborhoods, and cell 15 containing the rest of the region.</p>
  </figcaption>
</figure>

For each rescue trip and each volunteer, we calculate the number of rescues the volunteer has done in the rescue donor's cell, in the rescue recipient's cell, and across all cells. These counts are only up to the date of the given rescue, so that we could prevent data leakage. We also tried to include as features the volunteer's historical rescues in each cell, not just the donor's and recipient's cell. However, they did not contribute any predictive power and thus we leave them out of the final model. Closely related to this is the distance between the volunteer and the donor. It is unlikely that a volunteer would drive 30 miles to pick up a 

<figure>
    <img width="700" alt="image" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/90e036a0-62da-4797-b262-12bac0c3d13b">
  <figcaption>
  <p><strong>Figure 3:</strong> Data analysis results. </p>
  </figcaption>
</figure>

donation, as we show in Figure 3a. We measure the distance using the straight line distance based on geographic coordinates. Although the actual traveling distance might be a better indicator, we observe that the straight line distance already serves our purpose.

Aside from the geographical information, the length of time between the volunteer's registration on the platform and the rescue is also an important factor, as suggested by our collaborators at 412FR. We plot the histogram of this variable in Figure 3b. Immediately after registration, the volunteer is eager to claim a rescue to get a feel of the food rescue experience. If a volunteer has stuck with the program for an extended period and remains active, it is likely that they are a regular and dependable one as well, which is substantiated by the upward trend and plateau in Figure 3b around days 300–600. Thus, we include this feature in our prediction model.

Weather information is also an important factor in the prediction. Presumably rainy and snowy days would see a lower volunteer activity in general. However, the impact of inclement weather would fall disproportionately on volunteers who do not have a car or live in suburban areas. We use the Climate Data Online (CDO) service provided by the National Oceanic and Atmospheric Administration to access weather information.3 The CDO dataset contains weather information at the discretization level of days and weather stations. There are multiple weather stations in the Pittsburgh area and for each rescue, we select the data for the date of rescue and the station that is closest to the donor organization. As shown in Figure 3c, on wet days, relatively more volunteers who claim the rescue reside in downtown Pittsburgh (cells 4 and 7). Whereas on dry days, a lot more volunteers who live in the outer suburbs of Pittsburgh (cell 15) are active. In fact, we also saw a significant difference in the average distance between volunteer and donor for dry days (5.94 miles) and rainy days (5.22 miles), with a t-test p-value of 3 × 10− 8.

We build a neural network-based recommender system. We first detail our network architecture, and then discuss our approaches to address the unique challenges in the food rescue domain.

  | Layer | Operation | Hidden Units |
  | :-------------: | :-------------: | :-------------: |
  | 1  | Dense(ReLU)  | 384  |
  | 2  | Dense(ReLU)  | 2048  |
  | 3  | Dense(ReLU)  | 512  |
  | 4  | Dense(Logistic)  | 16  |

<figure>
  <figcaption>
  <p><strong>Table 1:</strong> Neural network architecture. </p>
  </figcaption>
</figure>

We show the neural network architecture in Table 1. The input to the neural network is the feature vector of a rescue-volunteer pair. The feature vector passes through four dense layers. Each layer is followed by a ReLU activation function, except for the last layer where we output a single number which is then converted to a number between 0 and 1 by the logistic function. This output represents the likelihood that this volunteer will claim this rescue trip. We use the cross entropy loss to train the neural network. To output a list of k volunteers to whom we send push notifications for a particular rescue at prediction time, we pass the feature vectors of the rescue-volunteer pairs for all volunteers on a fixed rescue through the network and rank the output to take the top k of them.

### 4.3. Negative Sampling
Our dataset exhibits an extremely high label imbalance. From March 2018 to March 2020, there are 6757 available rescue missions for training. Typically, each rescue mission is claimed by only one volunteer, and there are 9212 registered active volunteers in the Pittsburgh area. This means that theoretically, the ratio between negative and positive examples is over 9000:1. We can obtain two different sets of negative examples: one derived from push notifications (Dn) and the other from dispatcher calls (Dc). The Dc set is slightly smaller than the positive examples set Dp, while the ratio of |Dn| to |Dp| is approximately 700:1. When training the neural network, we always use all the examples from both Dp and Dc. However, for Dn, we randomly sample a subset of examples in each training episode. By doing this, we ensure that the negative examples from Dn do not dominate the training set, and at the same time, the "more certain" negative examples from Dc receive more emphasis than those from Dn. This entire procedure results in an overall ratio of approximately 3:1 between negative and positive samples in each batch.

### 4.4. Diversity and Online Planning
Let V denote the set of volunteers. On a particular day, we have a set of rescues R. The binary decision variable xij is equal to one if we decide to send push notification to volunteer j about rescue i. The first constraint indicates that for each rescue we will notify the top k volunteers. The second constraint is our diversity constraint, which makes sure that each volunteer receives at most b push notifications a day. The pij in the objective is the output from our trained neural network, representing the predicted likelihood that volunteer j is going to claim rescue I.

<img width="600" alt="image" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/7f9d7a84-5cae-4a51-89c1-3dd6a77d11b3">

&nbsp;

In Algorithm 1, when a food rescue arrives in the system, we sample the historical rescue data for trajectories. Typically, we would sample the rescues on the same weekday a week ago, two weeks ago, and so on. The underlying idea is that the same weekdays might have similar rescue patterns. This is because most donations that come to 412FR come from grocery stores or large companies/universities. Grocery stores often perform inventory counts on a weekly basis. Companies and universities often hold weekly events, with catered food. For each sampled day, we only take the trajectory from the time of the current rescue to the end of the day. Then, for each trajectory along with the current rescue, we obtain the neural network's predicted claim probabilities and solve the optimization problem Πi. Πi is similar to Π except that each volunteer now has their own remaining budget of push notification. Note that now everything in Πi is observed and known, whereas in Π the future rescues are unknown at the decision-making time. We keep only the part of the optimal solution that concerns the current rescue and discard the rest. Later, on Line 8 in Algorithm 1, for each volunteer, we sum over its value in the optimal solution across all the sampled trajectories. We take the top k volunteers as voted by these solutions, who become the ones we will send push notifications to for this current rescue.

We note that the optimization problem Π and Algorithm 1 are extremely flexible to account for many additional considerations. For example, we could use personal budget bj in Π and add additional constraints to represent the volunteer's push notification preferences. We could also add weights to the objective function to emphasize the importance of a particular rescue.

  | Model | HR@k (SD) | NDCG@k (SD) |
  | :-------------: | :-------------: | :-------------: |
  | NN  | **0.7269 (0.0310)**  | **0.1898 (0.0147)** |
  | RF(1:1)| 0.5989 (0.0395)  | 0.1319 (0.0303) |
  | RF(1:20)  | 0.6035 (0.0511)  | 0.127 (0.0053) |
  | GBDT(1:1)  | 0.6235 (0.0549)  | 0.1613 (0.0098) |
  | GBDT(1:20)  | 0.5394 (0.0152)  | 0.1023 (0.0086) |
  | SM(1:1)  | 0.4996 (0.0005)  | 0.1332 (0.0002) |
  | SM(1:20)  | 0.5219 (0.0125)  | 0.0948 (0.0030) |
  | Default  | 0.4392 (N/A)  | N/A (N/A) |

<figure>
  <figcaption>
  <p><strong>Table 2:</strong> Neural network architecture. </p>
  </figcaption>
</figure>

<figure>
  <img width="700" alt="image" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/b8255b72-54fd-4ef7-83df-543caac72f2a">
  <figcaption>
  <p><strong>Figure 4:</strong> Histograms of the number of push notifications received by each volunteer over all the 1373 rescues in the test set. The online planning algorithm has a budget of 6 notifications per day. </p>
  </figcaption>
</figure>

Recommender systems, in general, suffer from the diversity issue. This problem also exists in our model. In Figure 4, we plot the histogram of the number of push notifications received by each volunteer for the test set rescues. The neural network based recommender system, shown in yellow in Figure 4, exhibits an alarming bimodal distribution: most volunteers either receive almost no push notifications, or receive push notifications for almost every single rescue. We remark that although the number of volunteers in the rightmost bin (446 out of 9312) is much smaller than that in the leftmost bin (7458 out of 9312), the former is much more concerning. This is because they are typically the most “active” volunteers who have contributed the most to the food rescue program. In fact, these 446 volunteers contain 39 of the top 50 most frequent volunteers, and 51 of the top 100. If they left the platform due to too many notifications, which is likely to happen should the proposed recommender system get deployed, the loss to 412FR would be disproportionately high. 
On the other hand, the default distance-based notification scheme does not suffer from this issue, as shown in red in Figure 4. Although the majority of the volunteers still receive few push notifications, the notification frequency for each volunteer is capped at roughly once every two rescues.

We use our Algorithm 1 to improve the diversity of volunteer recommendations. As a preliminary and straightforward comparison, we ran our online planning Algorithm 1 with budget b = 6 push notifications per day using the rescues seven days ago as the sampled history. We plot its notification histogram in yellow in Figure 4. It is easy to see that the online planning algorithm achieves a push notification distribution much more similar to the default scheme, than the recommender system alone. It completely avoids sending push notifications about every single rescue to any particular volunteer.[16]

<figure>
  <img width="700" alt="image" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/8b656d94-61ee-4277-8ea9-ce3084b08e15">
  <figcaption>
  <p><strong>Figure 5:</strong> Histograms of the number of push notifications received by each volunteer over all the 1373 rescues in the test set, compared across different budget values. </p>
  </figcaption>
</figure>


## 5. Related/Similar Applications

| Companies | Rating System | Geolocation | Donation System | Language support | Recommandation System | Different Platforms | Discount System |
| :------------- | :-------------: | :-------------: | :-------------: | :-------------: | :-------------: | :-------------: | :-------------: |
| Foodmax-Wastemin  | X | X | X | X | X | X | X |
| Bringfood  |  | X | X | X | X |  |  |
| Wearephenix  | X | X |  | X | X | X | X |
| Lastminutesottocasa  |  | X |  |  | X |  | X |
| Foodsharing  |  | X | X |  | X | X |  |
| Yindii  | X | X |  | X | X | X | X |
| Flashfood  |  | X |  | X | X | X |  |
| Too Good To Go  | X | X |  | X | X | X | X |
| FoodCloud  |  | X |  | X |  |  | X |
| NoWaste  |  |  |  | X | X |  |  |
| Olio  | X | X | X | X |  | X |  |
| Kitche  |  | X | X | X | X | X |  |
| Nosh  | X | X |  | X |  |  | X |

### 5.1. Bringfood
Bringfood is a web application that helps food pantries and other nonprofit organizations in the US to deliver food directly to people in need. The Bringfood application takes an address list and defines multiple delivery routes. The user can control the number of delivery stops or the number of routes needed.[4]

### 5.2. Wearephenix
Phenix fights food waste, supports communities by donating surplus products, coaches businesses on efficient stock management, and promotes a fairer world. [5]

### 5.3. Lastminutesottocasa
Through SMSC's anti-waste system, supermarkets can significantly streamline operations. It cuts expiration date verification time by over 50% and reduces unsold product quantities, thus improving margins. Additionally, it automates sending enticing digital brochure offers to customers, fostering engagement and communicating the store's green commitment effectively. [6]

### 5.4. Foodsharing
Foodsharing.de is a German-based initiative committed to reducing food waste and promoting a sustainable approach to food consumption. The company operates as a platform that connects individuals, local businesses, and volunteers to rescue surplus food that would otherwise go to waste. [7]

### 5.5. Yindii
Thailand-based app to prevent food waste. An application that allows restaurants to sell their leftover food at a discount, especially during the COVID-19 period. [8]

### 5.6. Flashfood
An application that prevents the purchase of cheap products and food waste by seeing the discounted products around. The products previously paid by the user are supplied from the markets and a win-win situation occurs for both parties. [9]

### 5.7. Too Good To Go
They are on a mission to minimize food waste. They achieve this by connecting users of their app with stores that have surplus food.  This is one of the most common practices in Europe and America. It is very common especially among low-income groups and students. [10]

### 5.8. FoodCloud
They aim to transform surplus food into opportunities to make the world a kinder place. In addition, FoodCloud works with more than 600 Irish communities and provides food to those communities. The work carried out directly covers SDG 12.3 and SDG 2 of the United Nations and creates an active solution. [11]

### 5.9. NoWaste
Application for easily tracking, organizing, and managing food at home . Lists for the freezer, fridge, and pantry allow one to check remaining food, prioritize items for use, plan meals, create shopping lists, avoid unnecessary purchases, cut food waste, and save money. [12]

### 5.10. Olio
The Olio app aims to reduce food waste by connecting individuals and local businesses, allowing them to share surplus food with their communities rather than discarding it. [13]

### 5.11. Kitche
The Kitche app connects users with surplus food to individuals in the local community who are in need. Users list available surplus food items, and those interested can connect, and arrange pickup or delivery. The app focuses on sharing, reducing waste, and community-based redistribution of surplus food. [14]

### 5.12. Nosh
Nosh, the food waste app, connects surplus food providers with those in need, promoting sustainable food distribution. The app features expiration tracking, integrated shopping lists, stock checking, recipe suggestions, and discounted product options. It fosters a community-driven, efficient, and conscientious approach to managing and sharing food resources. [15]

## 6. Conclusion
In conclusion, the global issue of food waste has spurred the development of innovative platforms like FOODFULL-WASTELESS. This platform leverages mobile and web technologies, along with advanced features and machine learning-driven insights, to tackle the complexity of food waste management. The platform aims to provide a comprehensive solution by bringing together food donors and recipients, with the goal of reducing food waste and supporting those in need.The literature review has emphasized key factors and challenges in food waste management, such as logistics, food safety, behavioral change, data security, and sustainability. Machine learning plays a pivotal role in the success of such platforms by enabling various functions, including recommendation systems, matching donors with recipients, predictive analytics for food availability, data analytics for trends and patterns, food safety monitoring, user behavior analysis, notifications and reminders, multilingual support, user rating and feedback analysis, volunteer management, and administrative insights and analytics. These machine learning-driven capabilities optimize operations, enhance the user experience, and contribute to the reduction of food waste and food insecurity. Web programming and mobile development are fundamental components for platforms like FOODFULL-WASTELESS, ensuring a seamless and user-friendly experience on both web and mobile devices. Frontend and backend development are crucial for creating a fully functional and responsive platform. In terms of feature engineering, the study highlighted the importance of the time since volunteer registration, geographic information, and weather data in predicting and optimizing food rescue missions. In summary, the FOODFULL-WASTELESS platform and similar initiatives are making a significant contribution to addressing the global food waste problem through the integration of machine learning and various technical frameworks. By leveraging technology and data-driven insights, these platforms actively play a role in promoting a more sustainable and responsible approach to food distribution and consumption.

## 7. References
* [1] Luca Fraccascia, Alberto Nastasi, Mobile apps against food waste: Are consumers -willing to use them? A survey research on Italian consumers, Resources, Conservation & Recycling Advances, Volume 18, 2023, 200150, ISSN 2667-3789
* [2] Machine learning. (2023, November 6). In Wikipedia. https://en.wikipedia.org/wiki/Machine_learning
* [3] What is Web Programming. (n.d.). In The Power MBA. https://www.thepowermba.com/en/blog/what-is-web-programming
* [4] Bring Food, What is Bringfood?, https://bringfood.care/
* [5] Phenix, Who We Are, https://www.wearephenix.com/en/phenix/qui-sommes-nous/
* [6] https://www.lastminutesottocasa.it/
* [7] Foodsharing, Mission, https://foodsharing.de/
* [8] Yindii City Builder Trailer in Youtube, https://www.yindii.co/
* [9] FlashFood, How It Works, https://www.flashfood.com/#How-it-works
* [10] Too Good To Go, Introduction, https://www.toogoodtogo.com/en-gb/privacy-policy
* [11] Food Cloud, About Us, https://food.cloud/
* [12] No Waste, Home, https://www.nowasteapp.com/
* [13] Olio, Our Vision, https://olioapp.com/en/our-vision/
* [14] Kitche, How to use the app, https://kitche.co/tutorial/
* [15] Nosh, About, https://nosh.tech/#about
* [16] Zheyuan Ryan Shi, Leah Lizarondo, and Fei Fang. 2021. A Recommender System for Crowdsourcing Food Rescue Platforms. In Proceedings of the Web Conference 2021 (WWW '21), April 19–23, 2021, Ljubljana, Slovenia. ACM, New York, NY, USA 9 Pages.https://dl.acm.org/doi/fullHtml/10.1145/3442381.3449787#tab1

