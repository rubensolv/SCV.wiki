# PVAI with Machine Learning Bot
PVAIBot is a RTS playing bot written in Java for [MicroRTS](https://github.com/santiontanon/microrts). It has developed to MicroRTS AI Competition 2017 what will happen in the [CIG 2017](http://www.cig2017.com/).  
 
PVAI was building to use a portfolio with complete strategies based in [Potfolio Greedy Search](http://www.cs.mun.ca/~dchurchill/pdf/combat13.pdf) developed by [Dave Churchill](http://www.cs.mun.ca/~dchurchill/). The strategies that make up the bot are:    
* POWorkerRush    
* PORangedRush        
* POLightRush    
* POHeavyRush    
* RandomBiasedAI    
* EconomyRush    
* WorkerRushPlusPlus  
* LightDefense    
* RangedDefense    
* WorkerDefense    
* EconomyMilitaryRush    

The first five strategies exists in MicroRTS and was developed by [Santiago Ontañón](http://drexel.edu/cci/contact/Faculty/Ontanon-Santiago/). The others was created to provide many different behaviours didn't present in other strategies. Each one strategy can play a game in mode standalone but their behaviour is a limited factor and the results is not good. For fix this problem, the PVAI uses a voting schema able to combine each one behaviour in a powerful strategy. This idea has based by [Leandro Soriano Marcolino](http://www.lancaster.ac.uk/staff/sorianom/index.html) and your work [Diverse randomized agents vote to win](http://teamcore.usc.edu/papers/2014/diversity-strength.pdf) where show the power of votes between different agents.      
The number of different strategies is too big and because that the element time has became a problem, given that each one strategy need a slice of time for return your answer and this answer will go to a voting process and create the final actions for the player. In empiric tests, the size limit of portfolio was defined as four but in front of the numbers of existing strategies and the ability of their combinations, was necessary a path to discovery how much and what strategies will use.    
Each strategy and combination between strategies can be created a new behaviour and this behaviour can be better if confronting a particular AI.   
To define what strategy or combination will use, we seek to define how our enemy behaves. Based in a particular definition of the enemy the PVAI will use a specific combination of strategies. For create the model we used the [weka 3.8.1](http://www.cs.waikato.ac.nz/~ml/weka/) and the features selected for classify the enemy are:   
* Number of enemy bases    
* Number of enemy barracks    
* Number of enemy workers    
* Number of enemy light units    
* Number of enemy ranged units    
* Number of enemy heavy units    
* Time    
* Height of map    
* Width of map    
* LTD3 (based in SimpleSqrtEvaluationFunction3)    
* Distance between our base and the enemy more closest    

These information was used for training a model capable to classifying our enemy and this information was used to define the best strategy to use. So many classifiers are tested, [RandomForest](http://weka.sourceforge.net/doc.dev/weka/classifiers/trees/RandomForest.html), [NaiveBayes](http://weka.sourceforge.net/doc.dev/weka/classifiers/bayes/NaiveBayes.html) and other. However, the best results are founded in [IBk](http://weka.sourceforge.net/doc.dev/weka/classifiers/lazy/IBk.html) classifier.  

During the battle, every 100 cycles, the PVAI uses the model to try classifier our opponent and based in the answer choose the best strategy for win the battle.

*[Dependencies for Installation](https://github.com/rubensolv/PVAI-bot/wiki/Dependencies-for-Installation)    
*[Instructions for Use](https://github.com/rubensolv/PVAI-bot/wiki/Instructions-for-Use)
