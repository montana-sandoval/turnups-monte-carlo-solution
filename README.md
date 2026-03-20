# turnups-monte-carlo-solution
In this Monte Carlo simulation the Animal Crossing player will get an idea of when it may be best to sell their turnips for bells to get the highest profit. 
 The player will also know how many bells they should expect on average and how likely they are of loosing bells on their weekly investment of turnips if bought at a certain price (which in this written code is 100 bells per bundle). Monte Carlo simulations are generally limitless unless otherwise hindered by user error or coder. Other Monte Carlo simulations use other tools such as a Marcov Chain to get more accurate results. 
The probability mass function rates given in this code are estimates of the real numbers used in the game. Certain inaccuracies are bound to emerge because of this. 
A bundle of 10 turnips are not always bought for 100 bells so this model and its numbers would need to be modified with the value of turnips bought for one particular player. If a player would like to get a group of other Animal Crossing players and sell amoungst each other then this simulation would have to be run multiple times to get an idea of how the price changes for each of them so they can make the most profit. This would certainly minimize how much each of them has to chec turnip prices on thier respective games. 
Other mathematicians, coders, and Animal Crossing lovers have extended this simulation in other coding formats by using a Markov Chain Monte Carlo (MCMC) simulation which in turn creates a more accurate algorithm for other players to use to simulate game play throughout the week. 


Consider the following:
In the Nintendo game Animal Crossing players can buy a bundle of 10 turnips from Daisy Mae for a set amount of bells on a particular Sunday. Consider the turnip 'stock' for a particular player on a certain Sunday with initial value: P0 = 100 bells per bundle of turnips. Suppose that every 12 hours t the rate that the turnip price increases or decreases, rt, has the probability mass function P(rt = 0) = 0.13, P(rk = -0.3) = 0.1, P(rk = 0.6) = 0.05, P(rk = -0.2) = 0.09, P(rt = 0.5) = 0.1, P(rt = 0.3) = 0.08, P(rt = -0.1) = 0.052, P(rt = 0.6) = 0.14, P(rt = 0.2) = 0.018, P(rt = -0.4) = 0.1, P(rt = -0.2) = 0.08, P(rt = 0.1) = 0.06. Therefore the value at week t + 1 is Pt+1 = Pt + rtPt = Pt(1 + rt). 
The fist section of code simulates how the 'Turnip Stock' prices change over the course of a week. 


The next section simulates the turnips value over 10000 weeks with a histogram showing the distribution of the value of the turnips at the end of a week.


The third section estimates the mean and standard deviation of turnip prices being resold.
The average value of a bundle of 10 turnips bought for 100 bells is 165 bells with a standard deviation of around 153.


The last section calculates the probability that the turips value dropped throughout the week.
There is a 41% chance that the turnips a player buys from Daisy Mae on Sunday will lose thier value over the week.
