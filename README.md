## Professional Badminton: Smash Frequency & Win Percentage Analysis
# Motivation
For this project, I wanted to explore the relationship between offensive strategies in badminton and player performance. Since smashing is one of the most common offensive shots, I was curious about how its frequency and effectiveness relate to a player's win percentage. This led me to my main research question. Is there a relationship between how often and how successfully badminton players smash and their win percentage, and which variable has a stronger correlation with winning? By analyzing professional badminton match data, I hope to determine which variable is a better predictor of player success.

Dataset: https://github.com/wywyWang/CoachAI-Projects/tree/main
## Data Source 
The data for this project comes from the ShuttleSet dataset, which is publicly available through the CoachAI-Projects repository on GitHub. This dataset records detailed information about professional badminton matches, including shot types, player performance, and match outcomes. The original CSV files were downloaded and combined into a single dataset containing statistics for 35 professional players, including smash frequency, smash success rate, matches played, and win percentage. The combined dataset was then imported into R for visualization and statistical analysis.

## Visualization

<img width="516" height="318" alt="Screenshot 2026-11-26 at 6 27 02 PM" src="https://github.com/user-attachments/assets/3c06b5a7-6224-4ab2-80e1-1cfb52e43bae" />

**Figure 1.** This scatterplot shows the relationship between smash frequency and win percentage among professional badminton players. Each point represents a player, with the color gradient indicating the number of matches played. The regression line suggests a weak positive relationship between smash frequency and win percentage.

<img width="521" height="321" alt="Screenshot 2026-11-27 at 3 25 56 PM" src="https://github.com/user-attachments/assets/ed3ffcd4-2814-4670-9aeb-220bdc214ca9" />

**Figure 2.** This scatterplot shows the relationship between smash success rate and win percentage, with the color gradient representing the number of matches played. The nearly horizontal regression line suggests little to no linear relationship between the two variables.
## Statistical Modeling
<img width="467" height="228" alt="Screenshot 2026-11-27 at 4 06 59 PM" src="https://github.com/user-attachments/assets/9cce77ce-a78e-4fe6-a65d-11a365d19fb8" />


**Model 1.** Multiple linear regression of win percentage on smash frequency and success rate.

## Analysis
I chose to perform correlation and linear regression analysis to determine whether smash frequency or smash success rate is a better predictor of win percentage. With a sample size of 35 professional badminton players, these techniques help measure the strength and direction of the relationship between offensive performance and competitive success in badminton.

The first scatterplot produced an r-value of 0.2125, indicating a weak positive correlation between smash frequency and win percentage. In comparison, the second scatterplot produced an r-value of -0.0103, indicating almost no linear relationship between smash success rate and win percentage. Although smash frequency has a stronger correlation with win percentage, neither variable appears to be a strong predictor of competitive success. One limitation of this analysis is the relatively small sample size and the uneven number of recorded matches per player, which may explain some of the extreme win percentages. 

Overall, these results suggest that a more offensive playing style does not necessarily increase a player's chances of winning, as other factors such as defense, footwork, and shot placement may also influence match outcomes. This analysis could be improved by increasing the sample size and collecting data from more matches per player to obtain more reliable win percentages. Including additional variables, such as unforced errors and defensive success rates, could also help determine which aspects of player's performance contribute most to competitive success.
