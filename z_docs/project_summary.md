# FuxiCTR Project Summary

FuxiCTR is a configurable, reproducible, and efficient library for Click-Through Rate (CTR) prediction. It is designed to bridge the gap between academic research and industrial practice by providing a unified framework for implementing and benchmarking CTR models.

## Key Features

- **Multi-Framework Support**: Seamlessly supports both **PyTorch** and **TensorFlow**.
- **Extensive Model Zoo**: Includes implementations of 50+ state-of-the-art CTR models (e.g., DeepFM, DCN, DIN, etc.).
- **Decoupled Design**: Separates data preprocessing, model implementation, and experiment management.
- **Config-Driven**: Uses YAML files for all configurations, making experiments highly reproducible.
- **Efficient Data Loading**: Supports multiple data formats (CSV, Parquet, NPZ, TFRecord) with optimized dataloaders.
- **Automated Tuning**: Built-in support for hyperparameter tuning.

## Project Structure

```mermaid
graph TD
    A[Root] --> B[fuxictr/]
    A --> C[model_zoo/]
    A --> D[demo/]
    A --> E[experiment/]
    A --> F[data/]
    
    B --> B1[preprocess/]
    B --> B2[pytorch/tensorflow/]
    B --> B3[datasets/]
    
    C --> C1[Specific Models e.g., DeepFM, DIN]
    
    D --> D1[Usage Examples]
    
    E --> E1[Experiment Runners]
```

- **`fuxictr/`**: The core library containing preprocessing logic, base model classes, layers, and utilities.
- **`model_zoo/`**: A collection of model implementations built on top of the `fuxictr` core.
- **`demo/`**: Step-by-step examples for common workflows (e.g., building datasets, training models).
- **`experiment/`**: Scripts for running large-scale experiments and parameter tuning.
- **`data/`**: Small sample datasets for quick testing and demonstration.

## Core Interfaces & Workflow

The library follows a consistent workflow across different models and datasets.

### 1. Data Preprocessing (`fuxictr.preprocess`)
- **`FeatureProcessor`**: Defines how raw features (categorical, numerical, sequence) are handled (e.g., min-max scaling, vocabulary building).
- **`build_dataset`**: Converts raw data files (like CSV) into processed formats (like NPZ or Parquet) and generates a `feature_map.json`.

### 2. Feature Management (`fuxictr.features`)
- **`FeatureMap`**: A central registry that stores feature schemas, including embedding dimensions, vocabulary sizes, and feature types. It is loaded from `feature_map.json`.

### 3. Data Loading (`fuxictr.pytorch.dataloaders` / `fuxictr.tensorflow.dataloaders`)
- **`RankDataLoader`**: Provides an iterator-based interface to stream processed data into the model during training and evaluation.

### 4. Model Interface (`fuxictr.pytorch.models.BaseModel`)
All models in FuxiCTR inherit from a base model class that provides:
- **`fit()`**: Unified training loop with support for early stopping, model checkpointing, and logging.
- **`evaluate()`**: Standardized evaluation on various metrics (AUC, LogLoss, etc.).
- **`predict()`**: Inference interface for generating predictions.

## Standard Workflow Diagram

```mermaid
sequenceDiagram
    participant User
    participant FP as FeatureProcessor
    participant FM as FeatureMap
    participant DL as DataLoader
    participant Model as CTR Model
    
    User->>FP: build_dataset(raw_csv)
    FP-->>User: processed_data, feature_map.json
    User->>FM: load(feature_map.json)
    User->>DL: make_iterator(processed_data, FM)
    User->>Model: init(FM, configs)
    User->>Model: fit(train_gen, valid_gen)
    Model->>User: Best Model Checkpoint
    User->>Model: evaluate(test_gen)
```

## How to use

Users typically start by:
1. Defining feature specifications and model hyperparameters in YAML files.
2. Using a script (like those in `demo/`) to preprocess data.
3. Running the training script which loads the config, initializes the model, and starts the `fit()` loop.

