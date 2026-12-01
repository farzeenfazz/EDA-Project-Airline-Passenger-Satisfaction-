✈️ **My EDA Project: Airline Passenger Satisfaction**

I recently completed an Exploratory Data Analysis project on an airline passenger satisfaction dataset. 🛫 It has 30,000 passengers and 25 columns, covering demographics, travel type, class, flight distance, delays and 14 service ratings such as wifi, seat comfort, food and cleanliness. The target is whether a passenger was satisfied or neutral/dissatisfied. My goal was to find out what drives satisfaction. 🔍

I followed a clear process: inspect, clean, group, visualise and check outliers. Four Python libraries powered it. 👇

🔢 **NumPy: The Foundation**
NumPy handled the numerical work behind the scenes. I used it for quartile calculations in the IQR method and for clipping extreme values in the heavily skewed delay columns. The median arrival delay was 0 minutes, but the maximum reached 1,115, so careful numerical handling mattered. It also helped me treat rating values of 0, which mean "not applicable", as missing instead of as a score. ⚡

🐼 **Pandas: The Workhorse**
Pandas did most of the heavy lifting. I used it to load the data, check data types and drop the leftover index and ID columns. 🧹 It also flagged the quality issues: 97 missing values in arrival delay, no duplicate rows, and zeros hiding in several rating columns. Then groupby revealed the story. About 70% of Business class passengers were satisfied, against roughly 20% in Economy. Business travellers were satisfied about 59% of the time, versus 10% for personal travel, and loyal customers (48%) outscored disloyal ones (26%).

🎨 **Seaborn: The Storyteller**
Seaborn turned 30,000 rows into patterns I could see. Countplots and barplots compared satisfaction across class, travel type and customer type. 📊 Boxplots showed how skewed the delay data was, and a correlation heatmap showed which service ratings move together. Histograms with KDE curves showed the age and distance distributions, all with very little code and a clean style.

📈 **Matplotlib: The Control Panel**
Matplotlib gave me control over every detail: titles, axis labels, annotations, figure sizes and side-by-side comparisons of delays before and after outlier treatment. 🖌️ Without it, charts are just pictures. With it, they become something a reader understands quickly.

💡 **What I Found**
✅ Class and travel type are strongly linked to satisfaction
✅ Inflight wifi (2.72) and online booking (2.76) were the lowest-rated services
✅ Inflight service (3.65) and baggage handling (3.63) were rated highest
✅ Delays have extreme outliers that need careful treatment

⚠️ **The Biggest Lesson: Investigate Before You Remove**
IQR only flags potential outliers. A 1,000+ minute delay may be a real event, not a mistake, so I capped extreme values instead of deleting them. 🧠 Also, a "0" rating isn't a low score. It means "not applicable", and treating it wrongly would have distorted the averages.

🚀 **Key Takeaways**
✅ Understand what each value means before analysing it
✅ Keep the original data untouched
✅ Correlation does not prove causation
✅ Pair every chart with a short interpretation

This project sharpened my skills in cleaning, analysis and data storytelling, and set me up for predicting satisfaction with machine learning next. 💪

Which library do you reach for first on a new dataset? Tell me below! 👇

🔗 Project link: [add your GitHub or notebook link here]

#DataAnalysis #EDA #Python #NumPy #Pandas #Seaborn #Matplotlib #DataVisualization #DataScience #AirlineIndustry #LearningInPublic

---

The notebook I built earlier is for the Students Performance dataset, so it doesn't match this airline project. If you want, I can build the same kind of full EDA notebook for the airline data, and I can run it here because I already have your file.
