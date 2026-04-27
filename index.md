---
# Do not edit the text between these lines!
layout: default
---
# A Student Learning Analysis 
*A data driven look at how students learn best in COMP110*

--- 

### Idea Summary 
The course should feature more code-writing exercises during lecture because this will give students more hands-on practice and help them feel better prepared for similar exercises that are shown on quizzes, practice assignments, and the final exam. This would be most beneficial for students who learn best from repetition and practice. 

--- 

## Data Visualization 1: Understanding Scores 
 
In this first step, I will examine how students rated their overall understanding of the course material. Idea 2 focuses on implementing more code-writing exercises in the lectures. The understanding column in the survey acts as an important marker; if the survey shows that students reported low to moderate understanding, it could be indicated that more in-class practice would be beneficial. To begin this analysis, I will use the “understanding” column and convert it to integers, and visualize this using a barplot.  

![Understanding Bar Plot](static/imgs/understanding.png) 

**Interpretation:** 
This bar plot illustrates how students rated their understanding of the course material on a scale from 1(lost) to 7(understanding everything). If the distribution is accumulated toward the low/ middle values, this suggests that many students are not confident in their understanding. Hands-on coding practice is an effective way to help students build comprehension, which supports the addition of code-writing exercises during lecture to improve understanding. 

--- 

## Data Visualization 2: Programming Effectiveness 
 
Next, I will examine how effective students believe programming assignments are for learning the course material. Idea 2 argues that adding more code-writing exercises in class would improve students’ understanding, which is why the “programming_effective” column is relevant for my analysis. If the survey’s results show that students highly rate the effectiveness of programming assignments the idea for more hands-on coding would be supported as a strong learning tool. Similarly to “understanding”, I will select the “programming_effect” column, convert it to integers, and visualize its distributions using a barplot. 

![Programming Bar Plot](static/imgs/programming_effective.png) 

**Interpretation:** 
 This barplot visualizes how effective students believe the programming assignments are for learning the course material. The distributions of responses favor higher values (5,6, and 7), which indicates that students find hands-on coding practice to be a beneficial portion of COMP110. This supports idea 2’s claim. 

--- 

## Data Visualization 3: Difficulty Ratings 

Now, I will examine how difficult students find COMP110 overall. This is an important visualization to support idea 2, as it lets me know if more guided practice during lecture could help ease students’ confusion and improve understanding if students rate the class as highly difficult. To explore this, I will select the “difficulty” column, convert it to integers, and create a boxplot. The boxplot’s medium difficulty ratings and the dispersion of responses will help me understand whether or not idea 2 should be considered for the future of this course. 

![Difficulty Box Plot](static/imgs/difficulty.png) 

**Interpretation:** 
This boxplot shows the distribution of students' difficulty ratings on a scale from 1 (very easy) to 7(very difficult). The boxplot shows that the median difficulty rated by students lies in the middle range, which suggests a large number of students generally struggle with the course's material. In the previous analysis, programming assignments were rated as highly effective. The addition of more in-lecture code-writing practice may help reduce perceived difficulty by allowing students the opportunity for more hands-on practice and immediate feedback after in-lecture walkthroughs by the professor.

--- 

## Data Visulaization 4: Own Examples 
![Own Examples Violin Plot](static/imgs/own_examples.png)

**Interpretation:**
The violin plots show that most students reported moderate to high practice of writing code when confused on a topic. The density of student answers is the largest at 5, on a scale of 1-7. This suggests that most students are frequently writing to get a better grasp on tricky concepts. This supports idea 2 that more in-class code-writing practice and walkthroughs could be beneficial in supplementing students’ own code-writing practice outside of lecture. These in-class tutorials can reaffirm a student's knowledge and/or assist them with challenging topics. 

--- 

## Helper Function Analysis 
Using my helper function, I filtered the survey’s dataset to only include students who rated the difficulty of COMP110 as greater than or equal to 5. This subset of results represents the students who found the course challenging and would benefit from the implementation of my idea. Examining this specific group alls me to compare their understanding of course material to other responses from the entire dataset. If students who had higher difficulty ratings show lower understanding and/or depend on writing their own examples, this further supports the idea that additional in-lecture coding practice may help reduce students’ perceived difficulty and improve comprehension. 

--- 

## Conclusion 
When reviewing the four visualizations, a clear pattern is seen, in which students learn the most when they are actively engaged with code writing and experimentation. The “Understanding” scores clustered in the mid-range, which indicates that students are not fully confident in their mastery of the material. Also, coding assignments were rated to be highly effective by the students’ “programming_effective” survey results. This suggests that hands-on coding is one of the strongest learning components that is implemented in COMP110. Difficult ratings showed that a considerable number of students found the course to be challenging.  My helper function puts into perspective the substantial number of students who feel this way about the course. Lastly, the distribution of “own_examples” shown with the violin plot demonstrates that many students turn to writing their own code when confused, which reinforces the idea that hands-on practice is natural for students and acts as a beneficial learning strategy. When all of these factors are considered, the results support the claim of idea 2 that incorporating more guided code-writing exercises during lecture may improve understanding, reduce difficulty, and align the course with how students learn best. 

--- 

## Thanks for Reading My Analysis!