# Knowledge based artificial neural network (KBANN) Algorithm
## Abstract
Hybrid learning is an area where theoretical knowledge of a domain and a set of related training examples are used to train the system for more accurate classification and better generalization. This kind of system works better because it uses two source of information which helps to cover the missing information in one source from other. In this way, system learns better than other systems which work with only one source of information. In this work, KBANN is one such an algorithm described in detail along with an example, which follows hybrid learning approach, it map domain theories to neural network and refine it using a learning algorithm. 

## Introduction: 
Suppose, you are trying to teach someone to recognize a class of objects which it has never seen before then you may have two approaches as mentioned below:
1)	Hand-built classifiers
2)	Empirical learning

**_Hand-built classifiers_**: This teaching mechanism basically uses domain theory to teach about something rather than giving an extensive set of examples. In simple words, it's learning by being told. 

_Flaws_: These methods have certain lacking like these systems are non-learning systems and assume that their domain knowledge is complete. But in real-world problems completeness and correctness are big challenges. Apart from this, writing so many rules for the domain theory makes the system slow. Also, modifications of rule are difficult.

**_Empirical learning_**: This teaching approach focus on providing a lot of examples to a person without giving a explanations of why these example or the other belongs to this class member.

_Flaws_: Right and relevant feature selection based on the context is an important criteria for describing an object. In-appropriate feature selection may lead towards unknown description on an object. Complex features simplify learning but they are difficult, prone to error. While training, exceptional set of examples are not properly represented which results difficulty in handling uncommon cases.
Both these above mentioned teaching methods have flaws which do not encourage these methods to be generally applicable to learning tasks so some kind of hybrid system is needed which consist of both hand-built classifiers and empirical learning where a person learn both from theoretical and examples. One of such system is Knowledge based artificial neural network (KBANN), it is the successor of EBL-ANN algorithm.

## KBANN algorithm:
Brief idea: As presented using the figure 1, in this algorithm symbolic rules or hand-built classifiers are inserted into a neural network. Then the network is more tuned using standard learning algorithm like (back propagation) using various training examples. This more tuned or refined neural network works with better accurate classifier. This algorithm is nothing but a hybrid approach.
Below is a block diagram of knowledge based artificial neural network algorithm.
![](https://github.com/bits-mayank/KBANN/blob/master/1.jpg)

**Fig. 1**: Flow diagram for KBANN algorithm[1]

In this algorithm, feed forward neural network is used with logistic activation function. 
As presented in figure 1, there are majorly two components/algorithm in the KBANN i.e. 
1)	rules-to-network translator 
2)	a refiner

**Rules-to-network algorithm**: The objective of this algorithm is to map the rules to the neural network. This rule translation simplifies the learning problem by specifying the important “derived’ features.

Below are the mappings:

•	Final conclusion --> Output units 

•	Supporting facts --> Input units

•	Intermediate conclusion --> Hidden units

•	Dependencies --> Weighted connections

The rules which need to be translated to KBANN neural networks are horn clauses having constraints like the rules must be propositional, acyclic and hierarchically structured.

Rule-to-network algorithm steps:

_Step 1_. Rewrite rules so that disjuncts are expressed as a set of rules that each have only one antecedent. Here in figure 3, dotted line represents the negated antecedents and solid line un-negated antecedents. Antecedents are connected by arcs which represents cojuncts i.e. AND/OR trees.

For example: A :- E, F, G  can be writing as --> (A :- A`), (A` :- E, F, G)
![](https://github.com/bits-mayank/KBANN/blob/master/2.jpg)

**Fig. 2** Step 1[1]
_Step 2_. Map the rule hierarchical structure directly to the neural network.


![](https://github.com/bits-mayank/KBANN/blob/master/3.jpg)



