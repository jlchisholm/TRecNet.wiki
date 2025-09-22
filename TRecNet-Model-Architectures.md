This page contains diagrams for each of the model architectures, as well as which classifiers are compatible with which TRecNet models. However, note that none of the TRecNet models _needs_ a pre-trained classifier. The images and latex code can be found in the `diagrams/` directory.

Note that these diagrams only show the architecture of the nodes. Each architecture can be trained with different hyperparameters and some variations on the observables (e.g. number of input jets, whether to include $t\bar{t}$ system observables, and whether to sort extra b-jets based on charge or momentum) and can thus models with the same architecture can still give very different results.

# Jet Classifiers
### JetClassifier_v1

Compatible with: "TRecNet_tt_v1", "TRecNet_ttbb_v1", "TRecNet_ttbb_v2", "TRecNet_ttbb_v3", "TRecNet_ttbb_v4", "TRecNet_ttbb_v5"

<img src="https://github.com/jlchisholm/TRecNet/blob/main/diagrams/JetClassifier_v1/JetClassifier_v1.png" width=35% height=35%>

# Extra b-jet Classifiers
### bbClassifier_v1

Compatible with: "TRecNet_ttbb_v5"

<img src="https://github.com/jlchisholm/TRecNet/blob/main/diagrams/bbClassifier_v1/bbClassifier_v1.png" width=35% height=35%>

# TRecNet Models
### TRecNet_tt_v1

Compatible with: "JetClassifier_v1"

<img src="https://github.com/jlchisholm/TRecNet/blob/main/diagrams/TRecNet_tt_v1/TRecNet_tt_v1.png" width=60% height=60%>

# TRecNet for ttbb Models
### TRecNet_ttbb_v1

Compatible with: "JetClassifier_v1"

<img src="https://github.com/jlchisholm/TRecNet/blob/main/diagrams/TRecNet_ttbb_v1/TRecNet_ttbb_v1.png" width=65% height=65%>

### TRecNet_ttbb_v2

Compatible with: "JetClassifier_v1"

<img src="https://github.com/jlchisholm/TRecNet/blob/main/diagrams/TRecNet_ttbb_v2/TRecNet_ttbb_v2.png" width=65% height=65%>

### TRecNet_ttbb_v3

Compatible with: "JetClassifier_v1"

<img src="https://github.com/jlchisholm/TRecNet/blob/main/diagrams/TRecNet_ttbb_v3/TRecNet_ttbb_v3.png" width=65% height=65%>

### TRecNet_ttbb_v4

Compatible with: "JetClassifier_v1"

<img src="https://github.com/jlchisholm/TRecNet/blob/main/diagrams/TRecNet_ttbb_v4/TRecNet_ttbb_v4.png" width=65% height=65%>

### TRecNet_ttbb_v5

Compatible with: "JetClassifier_v1", "bbClassifier_v1"

<img src="https://github.com/jlchisholm/TRecNet/blob/main/diagrams/TRecNet_ttbb_v5/TRecNet_ttbb_v5.png" width=70% height=70%>

