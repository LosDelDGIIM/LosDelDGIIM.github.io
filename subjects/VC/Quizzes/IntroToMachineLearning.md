<br>

# Visión por Computador. Quizzes: Introduction to Machine Learning.

**Autor:** Arturo Olivares Martos
***

- **Asignatura:** Visión por Computador.
- **Grado:** Grado en Ingeniería Informática / Doble Grado en Ingeniería Informática y Matemáticas.
- **Profesor:** Pablo Mesejo.
- **Descripción:** Cuestionario de repaso de Introducción al Aprendizaje Automático (`3.1.IntroToMachineLearning_quizzes.pdf`).

______

1. What is the central idea of machine learning?
    - ( ) Writing explicit rules to describe the data
    - (x) Using data plus learning algorithms to uncover underlying patterns
    - ( ) Building symbolic reasoning systems
    - ( ) None of the above

2. When can't we apply machine learning algorithms?
    - ( ) There is no pattern to learn, only randomness
    - ( ) We can describe our problem mathematically
    - (x) We have no data whatsoever
    - ( ) We have data, but we know it's poorly annotated

<details>
  <summary>Respuesta</summary>
  <p>En la práctica se requiere que exista un patrón que aprender, que no podamos describirlo matemáticamente de forma directa y que dispongamos de datos (data + learning algorithms = machine learning). Sin datos en absoluto no es posible aplicar aprendizaje automático.</p>
</details>

3. Which statement best describes self-supervised learning?
    - ( ) It uses human-provided labels for every training example.
    - ( ) It learns a policy exclusively from rewards received from an environment.
    - (x) It derives supervisory signals or training targets from the data itself.
    - ( ) It necessarily requires only one labeled example per class

4. Observe the video ([ver vídeo en YouTube](https://www.youtube.com/watch?v=TmPfTpjtdgg)) and tell the machine learning paradigm that you think it's more likely being used?
    - ( ) Supervised Learning
    - (x) Reinforcement Learning
    - ( ) Unsupervised Learning
    - ( ) Self-supervised Learning

5. What do models "learn"/update in most cases?
    - ( ) Features
    - ( ) Labels
    - (x) Weights/parameters
    - ( ) Only hyperparameters

6. Which model has no proper "training" phase in the traditional sense and mainly memorizes data?
    - ( ) Logistic regression
    - (x) k-Nearest Neighbors (KNN)
    - ( ) Support Vector Machine
    - ( ) Decision Tree

<details>
  <summary>Respuesta</summary>
  <p>In k-nearest neighbors (KNN) there is no training step in the traditional sense: the only "training" that happens is memorizing the data (creating a local copy) so you can do a search and majority vote at prediction time.</p>
</details>

7. Discriminative vs. Generative: which pairing is correct (assuming inputs \\(X\\) and outputs \\(Y\\))?
    - ( ) Discriminative → \\(p(X)\\); Generative → \\(p(Y\\mid X)\\)
    - (x) Discriminative → \\(p(Y\\mid X)\\); Generative → \\(p(X)\\) or \\(p(X,Y)\\)
    - ( ) Discriminative → \\(p(X,Y)\\); Generative → \\(p(Y\\mid X)\\)
    - ( ) Both model \\(p(X)\\) only

8. In reinforcement learning, the learner mainly uses?
    - ( ) Exact labels for each state/situation
    - (x) A reward or penalty signal to learn a policy
    - ( ) No label or feedback at all
    - ( ) None of the above

9. Machine learning training via gradient descent is framed as?
    - ( ) A combinatorial enumeration problem
    - (x) An optimization problem minimizing a loss
    - ( ) A constraint satisfaction problem
    - ( ) A symbolic regression problem

<details>
  <summary>Respuesta</summary>
  <p>Training via gradient descent updates weights iteratively using \\(w_j := w_j - \\eta \\frac{\\partial E_{\\text{in}}(\\mathbf{w})}{\\partial w_j}\\), posing training as an optimization problem.</p>
</details>

10. Which model matches each graphical representation? <br> A. Linear classification (Perceptron) <br> B. Linear regression <br> C. Logistic regression <br><img src="./Images/ml_q10_models.png" alt="Representación gráfica de modelos lineales" width="550">
    - (x) A-1, B-2, C-3
    - ( ) A-2, B-1, C-3
    - ( ) A-3, B-2, C-1
    - ( ) A-1, B-3, C-2

11. Fill the table with the most common configuration of loss function and output units activation function: <br><table class="table table-bordered table-sm"><thead><tr><th>Problem</th><th>Loss Function</th><th>Output units activation function</th></tr></thead><tbody><tr><td>Regression</td><td>(a)</td><td>(d)</td></tr><tr><td>Binary Classification</td><td>(b)</td><td>(e)</td></tr><tr><td>Multiclass Classification</td><td>(c)</td><td>(f)</td></tr></tbody></table><br> 1 – Sigmoid &nbsp;|&nbsp; 2 – Mean Squared Error &nbsp;|&nbsp; 3 – Binary Crossentropy &nbsp;|&nbsp; 4 – Softmax &nbsp;|&nbsp; 5 – Identity/Linear &nbsp;|&nbsp; 6 – Categorical Crossentropy
    - (x) (a) 2, (b) 3, (c) 6, (d) 5, (e) 1, (f) 4
    - ( ) (a) 2, (b) 6, (c) 3, (d) 5, (e) 4, (f) 1
    - ( ) (a) 3, (b) 2, (c) 6, (d) 1, (e) 5, (f) 4
    - ( ) (a) 2, (b) 3, (c) 6, (d) 1, (e) 5, (f) 4

12. Overfitting is most closely associated with:
    - ( ) Too simple a model for a complex task
    - (x) Model memorizing training data and performing poorly on new data
    - ( ) Too high the learning rate
    - ( ) Infinite training time

<details>
  <summary>Respuesta</summary>
  <p>Overfitting occurs when the model is too complex or we have too little data, so it does not generalize properly to unseen examples.</p>
</details>

13. What role does the bias term play in linear models and neural nets?
    - ( ) Forces the decision boundary through the origin
    - (x) Shifts decision boundaries and adds flexibility
    - ( ) Prevents overfitting
    - ( ) Normalizes inputs

<details>
  <summary>Respuesta</summary>
  <p>Without bias, the weights only modulate the slope (e.g. of the sigmoid) and cannot shift the curve; the bias provides richness and flexibility in terms of functions that can be learned.</p>
</details>

14. Which learning rate matches each graphical representation? <br> A. \\(\\eta\\) too small <br> B. \\(\\eta\\) too large <br> C. \\(\\eta\\) just right <br><img src="./Images/ml_q14_lr.png" alt="Efecto del learning rate" width="550">
    - (x) A-1, B-2, C-3
    - ( ) A-2, B-1, C-3
    - ( ) A-3, B-2, C-1
    - ( ) A-1, B-3, C-2

15. Which validation scheme is the most extreme form of cross-validation?
    - ( ) 5-fold CV
    - (x) Leave-one-out (LOO)
    - ( ) Hold-out
    - ( ) Bootstrap only

16. With very small datasets and computationally inexpensive training, which evaluation strategy allows us to robustly estimate the performance of our model and, at the same time, allows us to maximize the number of training examples?
    - ( ) 5-fold CV
    - (x) Leave-one-out (LOO)
    - ( ) Hold-out
    - ( ) No validation

17. When dealing with very large models and datasets, which evaluation strategy is the most commonly used?
    - ( ) 5-fold CV
    - ( ) Leave-one-out (LOO)
    - (x) Hold-out
    - ( ) No validation

<details>
  <summary>Respuesta</summary>
  <p>With large datasets it is usually not worth doing k-fold cross-validation; a simple train/valid/test split (hold-out) is standard.</p>
</details>

18. "Data snooping" refers to:
    - ( ) Using only training data for all decisions
    - (x) Any leakage of test information into modeling decisions
    - ( ) Hyperparameter tuning on the validation set
    - ( ) Random initialization of weights

19. Which of the following situations could be considered data snooping:
    - ( ) Someone calculates the mean and standard deviation to standardize the data using all the examples (i.e. prior to any data partition).
    - ( ) We visualize the full dataset, and we have the impression that it's linearly separable. Consequently, we decide to use the Perceptron Learning Algorithm (PLA).
    - ( ) We have 3 candidate hypotheses (SVM, MLP, RF), and we decide which one is the best by looking at its performance in the test set.
    - (x) All of the above

20. Which pair below correctly distinguishes loss function vs evaluation metric?
    - ( ) Loss: measures generalization; Metric: drives optimization
    - (x) Loss: optimized during training; Metric: used to evaluate performance
    - ( ) Loss: computed only on test; Metric: only on train
    - ( ) Both are always identical

21. What is our actual goal in machine learning?
    - ( ) Minimizing training loss
    - ( ) Reaching zero gradient
    - (x) Generalizing to unseen data
    - ( ) Maximizing parameter count

22. Feature/variable scaling primarily aims to:
    - ( ) Make variables integer-valued
    - (x) Put variables on similar ranges to speed optimization
    - ( ) Reduce the need for cross-validation
    - ( ) Put variables on similar ranges to better understand their meaning

23. Which coefficients should we use to scale the test data?
    - ( ) Those calculated in test
    - (x) Those calculated before in training
    - ( ) It's the same

24. Assume standard mini-batch gradient descent, processing every example once per epoch. If our training set contains 10000 images and the batch size is 8, how many optimization iterations are there per epoch?
    - ( ) 1
    - ( ) 10
    - ( ) 1000
    - (x) None of the above

<details>
  <summary>Respuesta</summary>
  <p>\\(10000 / 8 = 1250\\) iterations (weight updates per epoch).</p>
</details>

25. Which statement about model choice and data type is correct?
    - ( ) Deep learning is unsuitable for sequential data
    - (x) For tabular data, tree-based models often have the right inductive bias
    - ( ) KNN is specifically designed to exploit spatial patterns in images
    - ( ) An autoencoder is usually best for graphs

26. In the classical learning-curve picture, which of the following pairs of graphs is correct? <br><img src="./Images/ml_q26_curves.png" alt="Curvas de aprendizaje clásicas" width="600">
    - (x) (a)
    - ( ) (b)

27. For a non-ordinal categorical feature (e.g., color = red, green, blue), which encoding usually avoids imposing an arbitrary numerical order?
    - ( ) Assign the integers 0, 1 and 2 to the categories.
    - (x) Use one-hot encoding, with one indicator per category.
    - ( ) Assign 10, 20 and 30, then standardize the resulting numbers.
    - ( ) Apply cosine/sine transformation.

28. When using early stopping to choose the training epoch, which dataset should normally be monitored?
    - ( ) The test set, to directly optimize the reported final score.
    - (x) The validation set, while keeping the test set untouched.
    - ( ) Only the training set, because validation is unnecessary.
    - ( ) All data merged together after every epoch.

29. Which statement about L1 and L2 regularization is generally correct?
    - (x) L1 tends to encourage sparse weights; L2 tends to reduce weight magnitudes without necessarily setting them to zero.
    - ( ) L1 and L2 always yield exactly the same optimal parameters.
    - ( ) L2 tends to encourage sparse weights; L1 tends to reduce weight magnitudes without necessarily setting them to zero.
    - ( ) Regularization guarantees perfect generalization.

30. What does the double-descent phenomenon show about model size and generalization?
    - ( ) Test error must always increase when a model has more parameters.
    - ( ) The smallest model always generalizes best.
    - (x) Test error can rise and then fall again as model capacity increases.
    - ( ) Training error must increase monotonically with model size.

31. Which of the following models is linear with respect to its trainable weights?
    - (x) \\(y = w_0 + w_1 x_1 + w_2 x_2^2\\)
    - ( ) \\(y = w_0 + w_1^2 x_1 + w_2 x_2\\)
    - ( ) \\(y = w_0 + w_1 w_2 x_1 + w_3 x_2\\)
    - ( ) \\(y = w_0 + \\sin(w_1 x_1) + w_2 x_2\\)

32. Consider a two-layer neural network with identity activations and no biases: \\(y = w_2(w_1 x)\\)
    - ( ) Linear in \\(x\\) and linear in \\((w_1, w_2)\\).
    - (x) Linear in \\(x\\), but nonlinear in \\((w_1, w_2)\\).
    - ( ) Nonlinear in \\(x\\), but linear in \\((w_1, w_2)\\).
    - ( ) Nonlinear in both \\(x\\) and \\((w_1, w_2)\\).
