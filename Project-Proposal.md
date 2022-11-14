Project Proposal

Date: 11/1/22

Team Members: Ari Grad, Nick Noboa and Dylan Haus

**Questions**

 1. What AI system are you interested in investigating further and why?

Primary Author: Nick/Dylan

Reviewer: Ari

Tic Tac Toe is traditionally played with two people, using X's and O's to mark a spot on a 3x3 grid with both players trying to place their marks in a consecutive vertical, horizontal or diagonal path to win.

- Complex Tic Tac Toe
  - Special rules
    - Hidden roles applied to players and AI
      - Hidden goal to win to win, lose to win, or draw to win
      - Can an AI adapt to these changes in rules?
        - Will these rules cause more problem space permutations, or will they look similar no matter what ruleset.
  - Adaptability
    - Minimize or maximize win/loss based on goal
    - AI adapts based on the goal, is it trying to win, lose, or tie?
    - If AI cannot adapt why? Can symbolic adapt, not but neural network?
      - Different methods/code methods.

2.What content knowledge (theories and concepts) does the AI system use?

Primary Author: Nick

Reviewer: Ari

- Theories & Concepts
  - Game Theory
  - Symbolic AI
  - Neural Networks
  - Reinforcement Learning
- Game Theory
  - Beating a human or AI player
  - Risk-reward
  - Changing established rules by having players try and lose or draw
- Symbolic AI
  - Minimax algorithm
    - Search algorithm to minimize loss for a given task
    - Used in game theory to search several possibilities for an optimum outcome
    - In Tic-Tac-Toe, an optimum outcome is winning
    - With special rules, the AI can maximize loss if the goal is to lose
    - Searches potential future states for end states in which AI wins (loses, or draws)
- Neural Networks
  - Implement a small neural network
  - Reinforcement learning
  - Training a model locally
  - Implementing the trained model into code seamlessly
- Reinforcement Learning
  - Model needs to be able to predict the move that will be most likely to lead to the desired outcome
  - We will be using a 3x3 board for the neural network to train on, because of this the number of combinations is relatively small compared to the games chess or go

3.What tools, platforms, and APIs are needed to develop the AI system?

Primary Author: Nick

Reviewer: Ari

- Tools
  - Python3
    - Minimax implemented using vanilla Python 3
    - Neural network library such as Keras
    - Supporting packages and libraries such as NumPy
- API's
  - None
- Platform
  - Machine with Python 3 (\>=3.6) interpreter installed
  - Virtual environment with dependencies installed
  - Small search space allows for neural network to be trained on CPUs or low-power GPUs

4.What example illustrates the basic "ingredients" of the AI system?

Primary Author: Nick/Dylan

Reviewer: Ari

- Symbolic
  - Search algorithms
    - Minimax algorithm
- Neuro / machine learning
  - Neural network
    - Reinforcement learning
- Checkers AI with Minimax
  - [https://github.com/techwithtim/Python-Checkers-AI](https://github.com/techwithtim/Python-Checkers-AI)
- Prior work/project work on this
  - [https://towardsdatascience.com/lets-beat-games-using-a-bunch-of-code-part-1-tic-tac-toe-1543e981fec1](https://towardsdatascience.com/lets-beat-games-using-a-bunch-of-code-part-1-tic-tac-toe-1543e981fec1)
  - [https://github.com/agrawal-rohit/tic-tac-toe-bot](https://github.com/agrawal-rohit/tic-tac-toe-bot)
  - [https://stackabuse.com/minimax-and-alpha-beta-pruning-in-python/](https://stackabuse.com/minimax-and-alpha-beta-pruning-in-python/)

5.What are the considerations for developing a safe and trustworthy AI system?

Primary Author: Nick/Dylan

Reviewer: Ari

- Understanding all outputs produced by the neural network
  - Can only play Tic Tac Toe within allowed game rules
  - Outputs are known - 'X' or 'O,' do not have to worry about other outputs
  - No social or ethical considerations required given these outputs
- Understanding all inputs given to the neural network
  - Inputs should be defined so that the model cannot go out of bounds
- AI systems that have potential to affect individuals negatively need to be well-understood
  - Tic Tac Toe game theory does not affect individuals outside of inconsequential game context
- AI behavior should be understood in most if not all contexts
  - Tic Tac Toe has simple rules, allowing for AI behavior to be precisely and explicitly documented
  - Given an input or feature we can look at the system and determine how it affects the prediction
  - Be able to distinguish what has the highest impact on the future prediction

6.What are the ethical considerations in determining the legitimate use of the AI system?

Primary Author: Nick/Dylan

Reviewer: Ari

- Is there any bias?
  - Needs to be understood and documented
  - No bias within Tic Tac Toe, not a concern in this project
- What should the AI be allowed to be used for?
  - Neural network is intended to be used for Tic Tac Toe
  - Limited capabilities of model to predict movies within a 3x3 board makes it highly unlikely to be used for other purposes
- Data Privacy
  - Users are not going to be entering any personal information when playing Tic Tac Toe
- Potential risks
  - Since there is no sensitive information being given by the player, there is very low risk for malicious actors or threats