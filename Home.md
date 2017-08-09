# PVAI with Machine Learning Bot
PVAIBot is a RTS playing bot written in Java for [MicroRTS](https://github.com/santiontanon/microrts). It has developed to MicroRTS AI Competition 2017 what will happen in the [CIG 2017](http://www.cig2017.com/).  
 
PVAI is a portfolio-based approach inspired by [Potfolio Greedy Search](http://www.cs.mun.ca/~dchurchill/pdf/combat13.pdf), developed by [Dave Churchill](http://www.cs.mun.ca/~dchurchill/), that differ in the
compositions of portfolio, using complete strategies instead of scripts. The strategies that make up the bot are:    
* ai.abstraction.POWorkerRush    
* ai.abstraction.PORangedRush        
* ai.abstraction.POLightRush    
* ai.abstraction.POHeavyRush    
* ai.abstraction.RandomBiasedAI    
* ai.pvai.EconomyRush    
* ai.pvai.WorkerRushPlusPlus  
* ai.pvai.LightDefense    
* ai.pvai.RangedDefense    
* ai.pvai.WorkerDefense    
* ai.pvai.EconomyMilitaryRush    

The first five strategies exists in MicroRTS and was developed by [Santiago Ontañón](http://drexel.edu/cci/contact/Faculty/Ontanon-Santiago/). The others were built to provide many different behaviours didn't present in other strategies. All these strategies can play a game in mode standalone but their deterministic behaviour is a limited factor, they have hard-coded approaches and this don’t produce good results. For fix this problem, the PVAI uses a voting schema able to combine each one behaviour in a powerful strategy. This idea was based by [Leandro Soriano Marcolino's](http://www.lancaster.ac.uk/staff/sorianom/index.html) when they show that [Diverse randomized agents vote to win](http://teamcore.usc.edu/papers/2014/diversity-strength.pdf) where show the power of votes between different agents.      
The size of our portfolio is very large, causing problems, given that each one strategy need a slice of time for return your answer and this answer will go to a voting process and create the final actions for the player. Empiric tests have shown that the portfolio size should be limited in four. Hence, was necessary a way to discovery how much and what strategies combination to use.     
Each strategy and combination between strategies can created a new behaviour and this behaviour can be better if confronting a particular AI.     
To define what strategy or combination will use, we seek to define how our enemy behaves. Based in a particular definition of the enemy the PVAI will use a specific combination of strategies. For create the model we used the [weka 3.8.1](http://www.cs.waikato.ac.nz/~ml/weka/) and the features selected and collected for each 100 cycles for classify the enemy are:    
**Informations about enemy units**
* Number of bases    
* Number of barracks    
* Number of workers    
* Number of light    
* Number of ranged    
* Number of heavy     
* Time    
* Height of map    
* Width of map    
* LTD3 (based in SimpleSqrtEvaluationFunction3)    
* Distance between our base and the enemy more closest    

These information was used for training a model capable of classifying our enemy and this information was used to define the best strategy combination to use. So many classifiers are tested as, [RandomForest](http://weka.sourceforge.net/doc.dev/weka/classifiers/trees/RandomForest.html), [NaiveBayes](http://weka.sourceforge.net/doc.dev/weka/classifiers/bayes/NaiveBayes.html) and others. However, the best strategy combination for confront the opponent are founded in [IBk](http://weka.sourceforge.net/doc.dev/weka/classifiers/lazy/IBk.html) classifier.  

During the battle, every 100 cycles, the PVAI uses the model to try classifier our opponent and based in the answer choose the best strategy for win the battle.

*[Dependencies for Installation](https://github.com/rubensolv/PVAI-bot/wiki/Dependencies-for-Installation)    
*[Instructions for Use](https://github.com/rubensolv/PVAI-bot/wiki/Instructions-for-Use)
