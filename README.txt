Intent Classifier for Music Director in a proposed Smart Backing Tracks AI System

This folder contains all files in Subsystem 2 of the System: Text to Intent, which I'm in charge in my Oxford MEng 3rd year group research project. Natural language inputs is classified into one of nearly 40 predefined intents.

NewArch_BERT_InferenceTest is the script to that tests the inference of the fine-tuned model.

To run the inference test, the model should be trained with a synthetic dataset. Run the NewArch_Syntehtic_Dataset_2 to generate a .csv file containing a synthetic dataset, then run NewArch_BERT_Train to obtain the fine tuned BERT model. 

The secondary classifier (an MLP) could be trained with the same dataset, with the NewArch_NN_Train script. Two classifiers could be tested altogether on user-inputted text through the NewArch_FinalClassifier script. 