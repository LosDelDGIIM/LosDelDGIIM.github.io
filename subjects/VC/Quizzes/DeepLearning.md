<br>

# Visión por Computador. Quizzes: Deep Learning and ConvNets.

**Autor:** Arturo Olivares Martos
***

- **Asignatura:** Visión por Computador.
- **Grado:** Grado en Ingeniería Informática / Doble Grado en Ingeniería Informática y Matemáticas.
- **Profesor:** Pablo Mesejo.
- **Descripción:** Cuestionario de repaso de Deep Learning y Redes Convolucionales (`4.2.DL_quizzes.pdf`). Incluye preguntas de opción única, opción múltiple, verdadero/falso y respuesta abierta.

______

1. Could this architecture be considered a ConvNet? Every unit in the network above corresponds to a perceptron like the one displayed on the left. Furthermore, the network also incorporates batch normalization and dropout. <br><img src="./Images/dl_q01_mlp.png" alt="Arquitectura MLP" width="550">
    - ( ) Yes
    - (x) No

2. Which layer is traditionally designed for spatial downsampling in a ConvNet?
    - ( ) Convolutional layer
    - (x) Pooling layer
    - ( ) Fully connected layer
    - ( ) Batch normalization layer

3. In a ConvNet, what is the main purpose of the activation function typically used after the convolutional and fully connected layers?
    - ( ) Faster training
    - (x) Introduce non-linearity
    - ( ) Improve regularization
    - ( ) Normalize input data

4. What is the main purpose of the kernel (filter) in a convolutional layer?
    - ( ) Reducing dimensionality
    - (x) Feature extraction
    - ( ) Model regularization
    - ( ) Gradient computation

5. Which of the following statements about transfer learning in ConvNets is true?
    - ( ) It requires retraining the entire model from scratch.
    - ( ) It needs to manually set some of the filters.
    - (x) It involves using pre-trained models.
    - ( ) It can only be applied to shallow networks.

6. What is the purpose of the "stride" parameter in a convolutional layer?
    - ( ) Control the learning rate
    - ( ) Define the size of the kernel
    - ( ) Specify the number of filters
    - (x) Set the step size for sliding the kernel

7. What is the role of data augmentation in training deep neural networks?
    - ( ) Increase model complexity
    - (x) Improve generalization
    - ( ) Reduce the number of parameters
    - ( ) Speed up training time

8. What does the term "padding" refer to in a convolutional layer?
    - ( ) Adding extra layers to the model
    - ( ) Performing missing data imputation
    - (x) Adding values around the input volume
    - ( ) Normalizing the input data

9. In the context of ConvNets, what is the purpose of the softmax activation function in the output layer?
    - ( ) Introduce non-linearity
    - ( ) Normalize the output into (not necessarily calibrated) probabilities in a regression problem
    - ( ) Speed up training convergence
    - ( ) Normalize the output into (necessarily calibrated) probabilities in a classification problem
    - (x) None of the above

10. In the context of ConvNets, what kind of operation do we visualize below, and how many extra parameters (weights) does it add to the network training? <br><img src="./Images/dl_q10_pool.png" alt="Operación de pooling" width="400">
    - (x) Average pooling, 0 parameters
    - ( ) Max pooling, 0 parameters
    - ( ) Average pooling, 4 parameters
    - ( ) 2x2 Convolution, 4 parameters

<details>
  <summary>Respuesta</summary>
  <p>Average pooling (2x2 with stride 2; the bottom-right output value is 19.5, rounded up to 20). Pooling layers add 0 learnable parameters.</p>
</details>

11. Could you associate images and computer vision tasks? <br> 1) instance segmentation <br> 2) object detection <br> 3) image classification <br> 4) semantic segmentation <br><img src="./Images/dl_q11_tasks.png" alt="Tareas de visión por computador" width="550">
    - (x) A-3, B-2, C-4, D-1
    - ( ) A-3, B-2, C-1, D-4
    - ( ) A-2, B-3, C-4, D-1
    - ( ) A-3, B-4, C-2, D-1

12. Which of the following statements related with Dropout is incorrect?
    - ( ) Dropout is mainly a regularization technique
    - ( ) It does not introduce any extra parameter (weight)
    - ( ) It does not make much sense to use \\(p = 1\\)
    - ( ) Usually, in common frameworks, training with dropout is slower than training without it
    - (x) It can only be used with fully connected layers

<details>
  <summary>Respuesta</summary>
  <p>Dropout can also be used in convolutional layers (not only fully connected layers). Training with dropout is usually slower because it requires creating dropout mask matrices, drawing random numbers, and multiplying masks with activations (plus inverted dropout).</p>
</details>

13. What would be your diagnosis/hypothesis if you get the following learning curves? <br><img src="./Images/dl_q13_curves.png" alt="Curvas de aprendizaje Q13" width="400">
    - ( ) We are overfitting the training set. Therefore, we need regularization.
    - ( ) Slow start: improper initialization of weights.
    - ( ) Underfitting scenario (our model is maybe too simple, and it cannot learn almost anything from the training set).
    - (x) Inappropriate/Unrepresentative validation set (it seems to be much easier than the training set)

14. What would be your diagnosis/hypothesis if you get the following learning curves? <br><img src="./Images/dl_q14_curves.png" alt="Curvas de aprendizaje Q14" width="400">
    - ( ) Overfit: model too large/dataset too small.
    - (x) Underfitting scenario (our model may require further training and/or higher capacity).
    - ( ) Learning rate maybe too large.
    - ( ) These learning curves show directly a good fit. No more training is required.

15. What would be your diagnosis/hypothesis if you get the following training curve? <br><img src="./Images/dl_q15_curve.png" alt="Curva de entrenamiento Q15" width="400">
    - ( ) Gradients not applied to weights.
    - ( ) Applied the negative of gradients.
    - ( ) Learning rate maybe too small.
    - (x) Not shuffling data after every epoch (periodical patterns in loss curve) or maybe learning rate too large.

16. What would be your diagnosis/hypothesis if you get the following learning curves? <br><img src="./Images/dl_q16_curves.png" alt="Curvas de aprendizaje Q16" width="400">
    - ( ) Overfitting scenario: there is a large generalization gap between training and validation.
    - (x) Inappropriate/Unrepresentative validation set.
    - ( ) Underfitting scenario (our model is maybe too simple, and it cannot learn the training set).
    - ( ) Learning rate maybe too large.

<details>
  <summary>Respuesta</summary>
  <p>The validation performance seems completely decorrelated from training, likely because the validation dataset has too few examples (higher variance and less diversity/representation).</p>
</details>

17. Here, we use the exact same architecture and training strategy. The only difference is that one of the following trainings was performed with \\(bs = 2\\) and the other with \\(bs = 128\\). Can you associate trainings and batch size? <br><img src="./Images/dl_q17_batchsize.png" alt="Comparación de batch size" width="600">
    - (x) (a) `bs = 2`, (b) `bs = 128`
    - ( ) (a) `bs = 128`, (b) `bs = 2`

<details>
  <summary>Respuesta</summary>
  <p>Smaller batch sizes (bs = 2) result in more iterations per epoch, longer epoch times, and noisier training loss curves, whereas larger batch sizes (bs = 128) have a smoothing effect on training loss and run faster per epoch.</p>
</details>

18. If we are doing better in validation than in training, like in the graph below, what are some of the main reasons for that? Mark all that apply. <br><img src="./Images/dl_q18_curves.png" alt="Validación mejor que entrenamiento" width="400">
    - [ ] Maybe the learning rate is too high.
    - [ ] This is a usual situation with Adam. We may change the optimizer from Adam to AdamW.
    - [x] Maybe we are training with dropout (which sacrifices training accuracy to get robustness and generalization in validation).
    - [x] Maybe our data augmentation strategy makes training harder than validation.

19. If we have a dataset with 60,000 images and we decide to use minibatches of 64 images, how many iterations will take to complete an epoch (assuming `drop_last=False`)?
    - R:= 938

<details>
  <summary>Respuesta</summary>
  <p>\\(60000 / 64 = 937.5 \\rightarrow 938\\) iterations (937 full minibatches + 1 minibatch with 32 images). With `drop_last=True`, it would be 937 iterations.</p>
</details>

20. Let's assume the following input volume and filters used: Input volume `224x224x3`, Filters used: `68` filters of `3x3` with `stride 2` and `no padding`. What is the resulting output volume (e.g. `HxWxC`)?
    - R:= 111x111x68

<details>
  <summary>Respuesta</summary>
  <p>\\(\\lfloor (224 + 2 \\cdot 0 - 3) / 2 \\rfloor + 1 = \\lfloor 110.5 \\rfloor + 1 = 111\\). Output volume: `111x111x68`.</p>
</details>

21. What is the number of parameters (weights) for this convolutional architecture? <br><table class="table table-bordered table-sm"><thead><tr><th>Layer Type</th><th>Kernel Size (for convolutional layers)</th><th>Input | Output dimension</th><th>Input | Output channels (for convolutional layers)</th></tr></thead><tbody><tr><td>Conv</td><td>3x3</td><td>32x32 | 30x30</td><td>3 | 15</td></tr><tr><td>BN</td><td>-</td><td>30x30 | 30x30</td><td>-</td></tr><tr><td>ReLU</td><td>-</td><td>30x30 | 30x30</td><td>-</td></tr><tr><td>MaxPooling</td><td>2x2</td><td>30x30 | 15x15</td><td>-</td></tr><tr><td>Conv</td><td>3x3</td><td>15x15 | 13x13</td><td>15 | 10</td></tr><tr><td>BN</td><td>-</td><td>13x13 | 13x13</td><td>-</td></tr><tr><td>ReLU</td><td>-</td><td>13x13 | 13x13</td><td>-</td></tr><tr><td>Dropout</td><td>-</td><td>13x13 | 13x13</td><td>-</td></tr><tr><td>FC</td><td>-</td><td>1690 | 50</td><td>-</td></tr><tr><td>BN</td><td>-</td><td>50 | 50</td><td>-</td></tr><tr><td>ReLU</td><td>-</td><td>50 | 50</td><td>-</td></tr><tr><td>FC</td><td>-</td><td>50 | 25</td><td>-</td></tr></tbody></table>
    - R:= 87755

<details>
  <summary>Respuesta</summary>
  <p>\\((3\\cdot 3\\cdot 3 + 1)\\cdot 15 + 2\\cdot 15 + (3\\cdot 3\\cdot 15 + 1)\\cdot 10 + 2\\cdot 10 + (1690\\cdot 50 + 50) + 50\\cdot 2 + (50\\cdot 25 + 25) = 420 + 30 + 1360 + 20 + 84550 + 100 + 1275 = 87755\\).</p>
</details>

22. According to the original paper, how does Dropout (with probability \\(p\\) of keeping the unit) operate at inference time (validation and test)? In other words, how classical dropout operates at inference time?
    - ( ) The same as training, removing some units.
    - (x) At test time, the unit is always present and the activations are multiplied by \\(p\\).
    - ( ) At test time, the unit is always present but you don't do anything in particular.
    - ( ) At test time, the unit is always present and the activations are divided by \\(p\\).

<details>
  <summary>Respuesta</summary>
  <p>During inference, all units are considered. Therefore, the final weights/activations would be larger than expected, so weights/activations are scaled by \\(p\\) (the probability of keeping a unit).</p>
</details>

23. If you take a ConvNet and remove all non-linearities, can you improve its overall capacity (i.e., its ability to approximate more complex and non-linear functions) if you...?
    - ( ) Increase the number of kernels per convolutional block
    - ( ) Increase the number of layers in your network
    - ( ) Increase kernels sizes
    - ( ) Train for more epochs
    - (x) None of the above

<details>
  <summary>Respuesta</summary>
  <p>Without non-linear activation functions, a composition of linear layers collapses into a single linear transformation and cannot approximate non-linear functions.</p>
</details>

24. What is a characteristic issue associated with saturating sigmoid activation functions?
    - ( ) Exploding gradients
    - ( ) Dead neurons
    - (x) Vanishing gradients
    - ( ) Dead ReLU units

25. What is the primary effect and disadvantage of dead ReLU units in a neural network?
    - ( ) They lead to exploding gradients.
    - ( ) They contribute to overfitting.
    - (x) They decrease the number of active units contributing to the learning process.
    - ( ) The network takes much longer to train (per epoch).

26. **[Q26.A]** Evaluate whether the following statement is true or false: *You typically use a linear activation function in an output unit for a multiclass classification problem.*
    - ( ) True
    - (x) False

27. **[Q26.B]** Evaluate whether the following statement is true or false: *You typically use cross-entropy loss in a regression problem.*
    - ( ) True
    - (x) False

28. **[Q26.C]** Evaluate whether the following statement is true or false: *A convolutional layer is approximately equivariant to translations.*
    - (x) True
    - ( ) False

29. **[Q26.D]** Evaluate whether the following statement is true or false: *Pooling helps to make the representation approximately invariant to very small translations of the input.*
    - (x) True
    - ( ) False

30. Let's say that you found an awesome network on some related work, but the input is not the same as the one of your problem (different dimensionality)... Mark all that apply:
    - [ ] Bad luck. Forget about it, you just cannot do anything.
    - [ ] Fine-tuning alone is always sufficient, without adapting or modifying anything else!
    - [x] You can adapt the network architecture, e.g., by modifying the first convolutional layer, adding convolutional blocks, or changing kernel sizes/strides.
    - [x] You can try to preprocess your input (e.g., resizing images or adapting the number of channels).

31. Let's imagine that I decide to incorporate a new type of layer into my neural model. Which of the following seems more reasonable to you?
    - ( ) Great! Let's include it straight away, and directly train our model!
    - (x) Wait... can we propagate gradients through this? Otherwise, standard end-to-end backpropagation may not work.
    - ( ) Wait... we should never introduce new layers that add more trainable parameters to the network!
    - ( ) It doesn't make sense to introduce more types of layers. We know from theory that convolutional layers, pooling layers, and fully connected layers are all we need to approximate any function.

32. How many multiplications are performed in the figure below (where we move from `32x32x128` to `28x28x32`, using `16` `1x1` filters and `32` `5x5` filters in `valid` mode)? <br><img src="./Images/dl_q29_conv1x1.png" alt="Convolución 1x1 seguida de 5x5" width="550">
    - R:= 12132352

<details>
  <summary>Respuesta</summary>
  <p>(a) \\(1 \\times 1 \\times 128 \\times 32 \\times 32 \\times 16 = 2,097,152\\) (~2.1M) mult. (b) \\(5 \\times 5 \\times 16 \\times 28 \\times 28 \\times 32 = 10,035,200\\) (~10M) mult. Total: \\(2,097,152 + 10,035,200 = 12,132,352\\) (~12.1M) multiplications.</p>
</details>

33. If you are working with a ConvNet whose training and validation accuracy are lower than expected, what would you think it would generally be a good strategy to follow?
    - ( ) Reduce the number of filters per convolutional block.
    - ( ) Increase regularization.
    - ( ) Reduce network depth.
    - (x) None of the above.

34. If we want to reduce spatial dimensionality in a ConvNet, what can we do?
    - ( ) Use a larger stride.
    - ( ) Use larger filters/kernels (with no padding).
    - ( ) Use pooling.
    - (x) All are correct.

35. **[Q32.A]** Evaluate whether the following statement is true or false: *In standard neural network training, gradient descent uses backpropagation.*
    - (x) True
    - ( ) False

36. **[Q32.B]** Evaluate whether the following statement is true or false: *In standard neural network training, backpropagation uses gradient descent.*
    - ( ) True
    - (x) False

37. **[Q32.C]** Evaluate whether the following statement is true or false: *The deeper layers of a neural network are typically computing more complex features of the input than the earlier layers.*
    - (x) True
    - ( ) False

38. **[Q32.D]** Evaluate whether the following statement is true or false: *The earlier layers of a neural network are typically computing more complex features of the input than the deeper layers.*
    - ( ) True
    - (x) False

<details>
  <summary>Respuesta</summary>
  <p>Gradient descent is the optimization method for minimizing a loss function using the gradient, while backpropagation is the method for calculating the gradient. Deeper layers compute more complex features than earlier layers.</p>
</details>

39. The following equations describe batch normalization: <br> \\(\\mu_j = \\frac{1}{N} \\sum_{i=1}^N x_{i,j} \\quad\\text{(Per-channel mean)},\\qquad \\sigma_j^2 = \\frac{1}{N} \\sum_{i=1}^N (x_{i,j} - \\mu_j)^2 \\quad\\text{(Per-channel var)}\\) <br> \\(\\hat{x}_{i,j} = \\frac{x_{i,j} - \\mu_j}{\\sqrt{\\sigma_j^2 + \\varepsilon}} \\quad\\text{(Normalized x)},\\qquad y_{i,j} = \\gamma_j \\hat{x}_{i,j} + \\beta_j \\quad\\text{(Output)}\\) <br> Assuming \\(\\varepsilon = 0\\), what would be the values for \\(\\gamma\\) and \\(\\beta\\) that the network should learn to recover the identity function (\\(y_{i,j} = x_{i,j}\\))?
    - ( ) \\(\\gamma = 0\\) y \\(\\beta = 1\\)
    - ( ) \\(\\gamma = 1\\) y \\(\\beta = 0\\)
    - (x) \\(\\gamma = \\sigma\\) y \\(\\beta = \\mu\\)
    - ( ) \\(\\gamma = \\mu\\) y \\(\\beta = \\sigma\\)

40. Fill the table with the most common configuration of loss function and output units activation function: <br><table class="table table-bordered table-sm"><thead><tr><th>Problem</th><th>Loss Function</th><th>Output units activation function</th></tr></thead><tbody><tr><td>Regression</td><td>(a)</td><td>(d)</td></tr><tr><td>Binary Classification</td><td>(b)</td><td>(e)</td></tr><tr><td>Multiclass Classification</td><td>(c)</td><td>(f)</td></tr></tbody></table><br> 1 – Sigmoid &nbsp;|&nbsp; 2 – Mean Squared Error &nbsp;|&nbsp; 3 – Binary Crossentropy &nbsp;|&nbsp; 4 – Softmax &nbsp;|&nbsp; 5 – Identity/Linear &nbsp;|&nbsp; 6 – Categorical Crossentropy
    - (x) (a) 2, (b) 3, (c) 6, (d) 5, (e) 1, (f) 4
    - ( ) (a) 2, (b) 6, (c) 3, (d) 5, (e) 4, (f) 1
    - ( ) (a) 3, (b) 2, (c) 6, (d) 1, (e) 5, (f) 4
    - ( ) (a) 2, (b) 3, (c) 6, (d) 1, (e) 5, (f) 4

41. Which of the following are reasonable ways of regularizing a neural network? Mark all that apply.
    - [x] Introduce loss penalties
    - [ ] Reduce the learning rate
    - [x] Introduce early stopping
    - [x] Introduce data augmentation
    - [ ] Remove dropout
    - [x] Reduce batch size

42. Which of the following is a characteristic of the phenomenon known as "deep double descent"?
    - ( ) The out-of-sample performance consistently improves as model complexity increases.
    - ( ) Overfitting increases as model complexity increases.
    - (x) Double descent leads to the model test accuracy first increasing and then decreasing as the number of training parameters increases, with a second increase at high model complexity.
    - ( ) Double descent leads to the model test accuracy first decreasing and then increasing as the number of training parameters increases, with a second decrease at high model complexity.
    - ( ) Deep double descent only occurs when training data is very large and noisy.

43. If we want to solve a multiclass classification problem, do we have to incorporate fully-connected (FC) layers at the end of our convolutional neural network?
    - ( ) Yes, we need, at least, one FC layer to classify our input images using softmax.
    - (x) No, it's not mandatory to incorporate FC layers. We could use global average pooling or global max pooling, for instance.
    - ( ) No, it's not mandatory to incorporate FC layers. We could include instance normalization at the output.

44. When applying transfer learning in computer vision, the most commonly fine-tuned layers are:
    - ( ) Input layers
    - (x) Layers near the output
    - ( ) Initial convolutional layers
    - ( ) Pooling layers

45. Which metrics are more appropriate for evaluating image regression models? Mark all that apply.
    - [ ] Accuracy
    - [ ] F1-score
    - [x] \\(R^2\\)
    - [x] Mean Absolute Error (MAE)

46. The primary purpose of batch normalization is to:
    - ( ) Reduce overfitting.
    - (x) Accelerate training.
    - ( ) Enhance the interpretability of features.
    - ( ) Improve model initialization.

47. In the classical learning-curve picture, which of the following pairs of graphs is correct? <br><img src="./Images/dl_q41_curves.png" alt="Curvas de aprendizaje clásicas" width="600">
    - (x) (a)
    - ( ) (b)

48. What is the main purpose of using dilated (atrous) convolutions in ConvNets?
    - ( ) To reduce the computational cost of convolutions without losing accuracy.
    - (x) To increase the receptive field of a filter without increasing the number of parameters.
    - ( ) To downsample the feature maps during training.
    - ( ) To improve generalization by introducing sparsity in weights.

49. When adapting a ConvNet for regression, which of the following changes is typically necessary in the final layer?
    - ( ) Use a sigmoid activation function in the final layer.
    - (x) Replace the softmax activation function with a linear activation function.
    - ( ) Reduce the depth of the network significantly.
    - ( ) Add a pooling layer before the final layer to aggregate features.

50. In image regression tasks using ConvNets, what is the impact of using mean absolute error (MAE) instead of mean squared error (MSE) as the loss function?
    - ( ) MAE penalizes larger errors more heavily than MSE.
    - (x) MAE is less sensitive to outliers, so their impact on training is contained.
    - ( ) MAE converges faster but is less robust to outliers compared to MSE.
    - ( ) MAE is unsuitable for image regression tasks due to its non-linearity.

<details>
  <summary>Respuesta</summary>
  <p>MSE is more sensitive to outliers than MAE because its penalty increases quadratically with the prediction error, whereas MAE increases linearly.</p>
</details>

51. In a ConvNet, why are larger kernels (e.g., 9×9) in the initial layers often replaced with smaller kernels (e.g., 3×3)?
    - (x) Smaller kernels are more computationally efficient and allow to increase the depth of the ConvNet.
    - ( ) Smaller kernels reduce the depth of the ConvNet, improving generalization.
    - ( ) Smaller kernels can always capture better features in the image.
    - ( ) Larger kernels are not compatible with deep learning frameworks.

52. Let's assume the following input volume and filters used: Input volume `14x14`, Filters used: `1` filter of `7x7` with `stride 3` and `padding 2`. What is the resulting output volume (e.g. `HxWxC`)?
    - R:= 4x4x1

<details>
  <summary>Respuesta</summary>
  <p>\\(\\lfloor (14 + 2 \\cdot 2 - 7) / 3 \\rfloor + 1 = \\lfloor 3.6667 \\rfloor + 1 = 4\\). Output volume: `4x4x1`.</p>
</details>

53. Let's assume the following input volume and filters used: Input volume `1743x1743`, Filters used: `1` filter of `5x5` with `stride 2` and `padding 3`. What is the resulting output volume (e.g. `HxWxC`)?
    - R:= 873x873x1

<details>
  <summary>Respuesta</summary>
  <p>\\(\\lfloor (1743 + 2 \\cdot 3 - 5) / 2 \\rfloor + 1 = \\lfloor 1744 / 2 \\rfloor + 1 = 873\\). Output volume: `873x873x1`.</p>
</details>

54. When replacing a Flatten + Fully Connected classification head with Global Average Pooling (GAP), which of the following statements is generally correct?
    - ( ) GAP always provides higher classification accuracy than fully connected layers.
    - (x) GAP reduces the number of learnable parameters and removes explicit position-specific classification weights.
    - ( ) GAP cannot be used for multiclass classification.
    - ( ) GAP and fully connected layers are always functionally equivalent.

55. In many conventional ConvNet architectures, how does the number of feature channels typically change as we move from early to deeper convolutional blocks, and why?
    - ( ) It decreases, because low-level visual features always require more channels than high-level features.
    - (x) It increases, allowing deeper layers to represent richer combinations of features while spatial dimensions are progressively reduced.
    - ( ) It remains constant, because convolutional layers cannot change the number of channels.
    - ( ) It must always equal the input image resolution.

56. When fine-tuning a pretrained convolutional neural network, what is the main rationale behind using discriminative learning rates?
    - ( ) To apply the same learning rate to every layer, ensuring consistent weight updates.
    - (x) To use smaller learning rates in earlier layers and larger learning rates in later layers, preserving useful pretrained representations while adapting the network to the new task.
    - ( ) To freeze all convolutional layers permanently and train only the classification head.
    - ( ) To automatically increase the learning rate whenever the validation loss increases.

57. How does the Learning Rate Finder help us select an appropriate learning rate for training a neural network?
    - ( ) It trains the model to convergence using several fixed learning rates and selects the one with the highest validation accuracy.
    - ( ) It progressively decreases the learning rate and selects the smallest value that produces a reduction in training loss.
    - (x) It performs a short training run while progressively increasing the learning rate, monitoring the training loss to identify a useful range before optimization becomes unstable.
    - ( ) It calculates the optimal learning rate analytically from the number of parameters and the training dataset size.

58. Which of the following best describes the 1cycle learning rate policy during neural network training?
    - ( ) The learning rate remains constant during each epoch and decreases only when the validation loss stops improving.
    - (x) The learning rate increases during an initial phase of training and then decreases to a very small value, following a single cycle over the entire training process.
    - ( ) The learning rate starts at its maximum value and decreases linearly throughout training, without any initial increase.
    - ( ) The learning rate increases and decreases once during every epoch, completing as many cycles as there are epochs.

59. In the context of neural network optimization, which of the following statements about sharp and flat minima is generally correct?
    - ( ) Sharp minima always achieve better generalization because they correspond to lower training losses.
    - ( ) Flat minima are necessarily global minima, whereas sharp minima are always local minima.
    - (x) Flat minima correspond to regions where small perturbations of the model parameters produce relatively small changes in training loss, and have been associated with better generalization in some studies.
    - ( ) Sharp and flat minima are distinguished exclusively by the number of parameters in the neural network.
