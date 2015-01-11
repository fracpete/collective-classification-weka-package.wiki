# Introduction

Collective classification does not quite fit into the usual Java API, hence it package comes with its own evaluation class:

    weka.classifiers.CollectiveEvaluation

# Cross-validation of single dataset

This example cross-validates the YATSI classifier on a single dataset and outputs the collected statistics.

    package org.example;

    import java.util.Random;

    import weka.classifiers.CollectiveEvaluation;
    import weka.classifiers.collective.meta.YATSI;
    import weka.core.Instances;
    import weka.core.converters.ConverterUtils.DataSource;

    public class CrossValidation {

      public static void main(String[] args) throws Exception {
        // load data, set class attribute to last
        Instances data = DataSource.read(args[0]);
        data.setClassIndex(data.numAttributes() - 1);
        
        // configure classifier
        YATSI yatsi = new YATSI();
        yatsi.setKNN(10);
        yatsi.setNoWeights(true);

        // cross-validate classifier
        CollectiveEvaluation eval = new CollectiveEvaluation(data);
        eval.crossValidateModel(yatsi, data, 10, new Random(1));
        
        // output evaluation results
        System.out.println(eval.toSummaryString());
      }
    }

# Using train, unlabeled and test set

In this example, we train a YATSI classifier with a small training set with known class labels and a dataset with unknown labels. The built classifier is then evaluated against a test data with known class labels, outputting the generated statistics.

    package org.example;

    import weka.classifiers.CollectiveEvaluation;
    import weka.classifiers.collective.meta.YATSI;
    import weka.core.Instances;
    import weka.core.converters.ConverterUtils.DataSource;

    public class TrainUnlabeledTest {

      public static void main(String[] args) throws Exception {
        // load training data, set class
        Instances train = DataSource.read(args[0]);
        train.setClassIndex(train.numAttributes() - 1);
        
        // load unlabeled data, set class
        Instances unlabeled = DataSource.read(args[1]);
        unlabeled.setClassIndex(unlabeled.numAttributes() - 1);
        
        // load test data, set class
        Instances test = DataSource.read(args[2]);
        test.setClassIndex(test.numAttributes() - 1);
        
        // configure classifier
        YATSI yatsi = new YATSI();
        yatsi.setKNN(10);
        yatsi.setNoWeights(true);
        
        // build classifier
        yatsi.buildClassifier(train, unlabeled);
        
        // evaluate classifier
        CollectiveEvaluation eval = new CollectiveEvaluation(train);
        eval.evaluateModel(yatsi, test);
        System.out.println(eval.toSummaryString());
      }
    }
