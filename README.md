# DISSERTATION-R227543Y
THIS IS A FRAUD DETECTION CODE  FOR FIVE CLLASSIFICATION MODELS
This dissertation investigates intelligent and explainable machine learning for vehicle
insurance fraud detection, with particular attention to the combined problems of class
imbalance, model interpretability, and practical deployment value. Using the Oracle
Vehicle Insurance Fraud Dataset as a proxy analytical environment, the study compares
five supervised classification models: Logistic Regression, Decision Tree, Random
Forest, XGBoost, and LightGBM. The study further evaluates class imbalance handling
strategies, including synthetic oversampling, under-sampling, and class-weight-based
cost-sensitive learning, in order to improve minority-class fraud detection.
Explainability is incorporated through SHAP and LIME so that the final model can be
interpreted at both global and individual-claim levels. The deployed best-F1 model,
XGBoost with Balanced Weights, achieves an F1-score of 0.7117, a PR-AUC of 0.7761,
and a ROC-AUC of 0.9772 on the held-out test set, representing a 12.9-fold improvement
over a naive classifier at the observed fraud prevalence of 6.0\%. The best
cost-benefit model, LightGBM with Random Under-Sampling, yields an estimated ROI of
149.2\% under proxy insurer cost assumptions. Model performance is evaluated using
accuracy, precision, recall, F1-score, ROC-AUC, PR-AUC, and cost-benefit
considerations, reflecting both technical effectiveness and operational usefulness. By
integrating comparative modelling, imbalance handling, explainability, and
business-oriented evaluation within a Zimbabwe-focused discussion, the study seeks to
develop a fraud detection framework that is technically robust, interpretable, and
practically relevant to Zimbabwe's constrained insurance environment.
 
