Welcome to the Udacity wiki!
Project for Intro to Descriptive Statistics
Questions for Investigation
1. Histogram of card values
2. Repeatedly Sample the Deck
3. Descriptive Statistics for the Distribution
4. Histogram of the Sampled Cards
5. Estimates about Future Draws
Questions for Investigation
This experiment will require the use of a standard deck of playing cards. This is a deck of fifty-two cards divided into four suits (spades (♠), hearts (♥), diamonds (♦), and clubs (♣)), each suit containing thirteen cards (Ace, numbers 2-10, and face cards Jack, Queen, and King). You can use either a physical deck of cards for this experiment or you may use a virtual deck of cards such as that found on random.org (http://www.random.org/playing-cards/).

For the purposes of this task, assign each card a value: The Ace takes a value of 1, numbered cards take the value printed on the card, and the Jack, Queen, and King each take a value of 10.

First, create a histogram depicting the relative frequencies of the card values.
Now, we will get samples for a new distribution. To obtain a single sample, shuffle your deck of cards and draw three cards from it. (You will be sampling from the deck without replacement.) Record the cards that you have drawn and the sum of the three cards’ values. Repeat this sampling procedure a total of at least thirty times.
Let’s take a look at the distribution of the card sums. Report descriptive statistics for the samples you have drawn. Include at least two measures of central tendency and two measures of variability.
Create a histogram of the sampled card sums you have recorded. Compare its shape to that of the original distribution. How are they different, and can you explain why this is the case?
Make some estimates about values you will get on future draws. Within what range will you expect approximately 90% of your draw values to fall? What is the approximate probability that you will get a draw value of at least 20? Make sure you justify how you obtained your values.
1. Histogram of card values
library(ggplot2)

# make the deck
faces <- c("Ace", as.character(seq(2,10)), "Jack", "Queen", "King")

values <- rep( c(seq(1,9), rep(10,4)), 4)

deck <- data.frame(cards=c(paste0(faces," of spades"), paste0(faces," of hearts"), paste0(faces," of diamonds"), paste0(faces," of clubs")), values=rep( c(seq(1,9), rep(10,4)), 4), stringsAsFactors=FALSE)


# make the histogram
ggplot(deck, aes(x=values)) + 
  geom_histogram(binwidth=1, origin=-0.5, col="red", fill="royalblue", alpha=0.5) + 
  labs(x="Value", y="Count", title="Card Value Histogram") +
  scale_x_continuous(breaks = seq(1,10), limits=c(0.5,10.5)) +
  scale_y_continuous(breaks = seq(0,16,4))


2. Repeatedly Sample the Deck
# the number of cards to pick
m <- 3

# the number of times to sample the deck
n <- 10000

# initialize the data frame
samples <- data.frame(matrix(nrow=n, ncol=m+1))
colnames(samples) <- c(paste0("card", seq(1:m)), "sum")

# sample the deck n times, drawing m cards
set.seed(1)
for(s in seq(1,n)){
  pick_m <- sample(52,m)
  samples[s,1:m] <- deck$cards[pick_m]
  samples$sum[s] <-sum(deck$values[pick_m])
}

# save the 
write.csv(samples,"samples.csv")
3. Descriptive Statistics for the Distribution
Measures of central tendency
Mean: 19.6546
Median: 20
Mode: 21
Measures of variation
IQR: 8
Variance: 28.61136
Standard Deviation: 5.3489588
4. Histogram of the Sampled Cards
# make the histogram
ggplot(samples, aes(x=sum)) + 
  geom_histogram(binwidth=1, col="red", fill="royalblue", alpha=0.5) + 
  labs(x="Sum of 3 Cards", y="Count", title=sprintf("3 Card Sum Histogram (n = %d)",n)) +
  scale_x_continuous(breaks = seq(3,30,3), limits=c(3,30))


5. Estimates about Future Draws
Within what range will you expect approximately 90% of your draw values to fall?
90% of the draw values should fall within the 5th percentile and the 95th percentile. The z-scores that correspond to these percentiles are -1.645 and 1.645, respectively. For our estimated mean of 19.65 and our estimated standard deviation of 5.35, these z-scores correspond to 10.86 and 28.45. Therefore, we expect approximately 90% of the draw values to fall in the range (10.86, 28.45).
What is the approximate probability that you will get a draw value of at least 20?
Using our estimated mean and standard deviation, 20 corresponds to a z-score of 0.065. Using this, we find that the probability that the draw value will be less than 20 is 0.526. Therefore, the probability that the draw value will be at least 20 is 0.474.