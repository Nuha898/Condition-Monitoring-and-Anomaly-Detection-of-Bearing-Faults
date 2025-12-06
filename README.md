# Condition-Monitoring-and-Anomaly-Detection-of-Bearing-Faults
In this repository, the code related to Condition Monitoring and Anomaly Detection of Bearing Faults work is provided.

# Dataset
The datasets are from Professor Sang Bin Lee's group from Korea University.
Dataset link - https://home.eecs.korea.ac.kr/publications/database

# Algorithms
Here is the algorithm folder link - [MScThesis_Nuha](https://github.com/nadaelbou/MScThesis_Nuha.git)
It contains **Matlab Code** and **Python Code** folders.

# Matlab Code Structure
The following Matlab scripts are included in the algorithm package. Descriptions will be added later.

- **s0_Main_Script.m:** Main controller script that runs the entire workflow...

- **s1_LoadDatafiles.m:** Loads all raw .mat sensor files (current, voltage, vibration) from Healthy, Bearing Fault, and Eccentric Fault datasets under both DOL and VFD operating conditions. The script parses filenames to extract load level, fault type, frequency, and signal name, rescales voltage/current signals, and organizes everything into a structured workspace variable named CommonSensorStdState for later processing.

- **s2_Select_Datasets.m:** Selects the specific signals used for analysis from the loaded dataset structure. This script extracts the axial vibration (ac2) and phase-B current (cur2) from Healthy, Bearing Fault, and Eccentric Fault cases at 100% load (DOL). It organizes them into Data_h, Data_bf, and Data_ef structures, each including the sampling frequency, to be used by subsequent plotting, feature extraction, and classification scripts.

- **s3_Plot_TimeDomain.m:** Plots the selected signals in the time domain for a given dataset (e.g., Healthy, Bearing Fault, Eccentric Fault). The script removes DC offset, generates time-domain plots for vibration, flux, voltage, and current signals (when available), and saves each plot as .fig and .png files in an output folder (Outputs/TimeDomain or a user-defined path) organized by condition label.

- **s4_Plot_FFT.m:** Computes and plots the single-sided FFT of the available signals in a given dataset (e.g., Healthy, Bearing Fault, Eccentric Fault). The script can be used either for a single condition or to compare two conditions on the same plot. It removes DC, applies a Hann window, saves the FFT data to .mat files, and exports the FFT figures as .fig and .png files under Outputs/FFT (or a user-defined folder), organized by label and comparison pair.

- **s5_Plot_TimeFrequency_Current.m:** Computes and plots time–frequency representations of the current signals (cur1, cur2, cur3) for a given condition. The script applies a 60 Hz notch filter, removes transients, normalizes the signals, and then generates normalized CWT and STFT plots up to a chosen frequency range (e.g., 0–1000 Hz). All figures are saved as .fig and .png files under Outputs/TimeFrequency/Current in subfolders named by the condition label.

- **s6_Plot_TimeFrequency_Vibration.m:** Computes and plots time–frequency representations of the vibration signals (ac0, ac1, ac2) for a given condition. The script trims transients, applies a band-stop filter around 30 Hz, normalizes the signals, and then generates normalized CWT and STFT plots up to a chosen frequency range (e.g., 0–1000 Hz). All figures are saved as .fig and .png files under Outputs/TimeFrequency/Vibration in subfolders named by the condition label.

- **s7_Load_FeData.m:** Builds the FeData_h, FeData_bf, and FeData_ef structures used for feature extraction. For Healthy, Bearing Fault, and Eccentric Fault cases, it collects phase-B current (cur2) and axial vibration (ac2) signals at all load levels (0%, 50%, 75%, 100% DOL) from CommonSensorStdState and stores them together with the common sampling frequency.

- **s8_Extract_Features_FromSignals.m:** Extracts 32 statistical features (20 time-domain and 12 frequency-domain) from segmented current (cur2) and vibration (ac2) signals at all load levels. The script windows each signal, computes features for every segment, organizes them per load, tags the feature names according to the dataset label (Healthy, BF, EF), and saves the results in structured .mat files under the Features/sensor/ folder. It also exports the feature matrices and labels to the MATLAB workspace for later training and analysis.

- **s9_RanFor_FeatImp.m:** Trains a Random Forest classifier to distinguish Fault (Bearing Fault + Eccentric Fault) from Healthy using the previously saved feature matrices for a single sensor (cur2 or ac2). It loads the per-load feature sets, stacks all loads, builds the Healthy vs Fault dataset, computes out-of-bag permuted predictor importance, and plots/saves a bar chart of the most important features under Outputs/FeatureImportance/sensor/.

- **s10_RanFor_FeatImp_EF_cur2.m:** Trains a Random Forest specifically to distinguish Eccentric Fault from Healthy using only the cur2 sensor features. It loads the feature matrices for Healthy and Eccentric Fault, stacks all load levels, builds the dataset, computes out-of-bag feature importance, and saves the resulting bar plots to Outputs/FeatureImportance/Eccentric_Fault/. This script focuses solely on cur2 and isolates the EF vs Healthy classification scenario.

- **s11_RanFor_FeatImp_BF_ac2.m:** Trains a Random Forest specifically to distinguish Bearing Fault from Healthy using only the ac2 vibration features. It loads the feature matrices for Healthy and Bearing Fault, stacks all load levels, builds the dataset, computes out-of-bag feature importance, and saves the bar plots of the most informative features to Outputs/FeatureImportance/Bearing_Fault/. This script focuses solely on ac2 and isolates the BF vs Healthy classification case.

- **s12_RanFor_FeatImp_EF_ac2.m:** Trains a Random Forest specifically to distinguish Eccentric Fault from Healthy using only the ac2 vibration features. It loads the Healthy and Eccentric Fault feature sets, stacks all loads into one dataset, computes out-of-bag feature importance, and saves bar plots of the most important features to Outputs/FeatureImportance/Eccentric_Fault/. This script focuses on the EF vs Healthy classification using vibration data.

- **s13_Generate_TFR_Dataset.m:** Generates a full Time–Frequency Representation (TFR) image dataset for machine learning. Using Data_h, Data_bf, and Data_ef from the workspace, the script segments cur2 and ac2 signals into overlapping windows, applies the same preprocessing and notch filtering logic used in the plotting functions, and produces normalized CWT and STFT images for each window. The images are saved as JPG files under Outputs/TFR Dataset/Condition/Sensor/, creating a dataset suitable for CNN-based classification.


# Python Code Structure
The following Python notebooks are included in the algorithm package. Descriptions will be added later.
- **Read_Data_Selected_Features.ipynb:** Loads the MATLAB .mat files containing the selected features for Healthy, Bearing Fault, and Eccentric Fault cases (either ac2 or cur2, depending on availability). It generically parses the Selected_* feature structures, collects per-load feature matrices (Load_0, Load_50, Load_75, Load_100), builds a unified Python dictionary (data_dict), and prints shapes and feature-label information to verify that the selected feature sets are correctly read and ready for use in later classification notebooks.

- **Read_Data_cur2_ac2.ipynb:** Loads the full feature sets saved in All_Healthy_Features.mat, All_Bearing_Fault_Features.mat, and All_Eccentric_Fault_Features.mat for a chosen sensor folder (cur2 or ac2). It automatically finds the All_*_Features container in each .mat file, extracts per-load feature matrices (Load_0, Load_50, Load_75, Load_100), builds a structured data_dict, and defines convenient variables (healthy_data, bearing_fault, ecc_data, and their feature_labels). The notebook prints shapes and label counts to verify that all feature data have been read correctly before model training.

- **script_mlp_ac2_selected.ipynb:** Trains an MLP classifier on the selected feature sets exported from MATLAB. The notebook loads the Selected_Healthy/Bearing_Fault/Eccentric_Fault_Features_ac2 .mat files, converts per-load feature matrices into a single pandas DataFrame with fault, modality, and load columns, selects the desired modality, and builds a scikit-learn pipeline (StandardScaler + MLPClassifier). It performs a train–test split, fits the MLP, reports test accuracy and a detailed classification report, and visualizes the confusion matrix using a seaborn heatmap.

- **script_mlp_cur2_ac2.ipynb:** Trains an MLP classifier on all features stored in the All_Healthy/Bearing_Fault/Eccentric_Fault_Features.mat files for a chosen sensor folder (cur2 or ac2). The notebook loads the per-load feature matrices into a single pandas DataFrame, normalizes and aligns feature names across classes, selects the desired modality, and builds a scikit-learn pipeline (StandardScaler + MLPClassifier). It performs a stratified train–test split, fits the model, reports test accuracy and a classification report, and visualizes the confusion matrix with seaborn.

- **script_svm_ac2_selected.ipynb:** Trains an SVM classifier on the selected axial vibration (ac2) feature set. The notebook loads Selected_Healthy/Bearing_Fault/Eccentric_Fault_Features_ac2 .mat files, converts per-load matrices into a single pandas DataFrame with fault, modality, and load columns, filters to modality == "ac2", and builds a scikit-learn pipeline (median imputer + StandardScaler + RBF-kernel SVC with class_weight='balanced'). It performs a stratified train–test split, evaluates accuracy, and visualizes the confusion matrix with seaborn.

- **script_svm_cur2_ac2.ipynb:** Trains an SVM classifier on all features stored in the All_Healthy/Bearing_Fault/Eccentric_Fault_Features.mat files for a chosen sensor folder (cur2 or ac2). The notebook loads per-load feature matrices into a unified pandas DataFrame, normalizes feature names, filters to the selected modality, and builds a scikit-learn pipeline (median imputer + StandardScaler + RBF-kernel SVC with class_weight='balanced'). It performs a stratified train–test split, evaluates accuracy, and plots the confusion matrix using seaborn.

- **script_xgboost_ac2_selected.ipynb:** Trains an XGBoost classifier on the selected axial vibration (ac2) feature set. The notebook loads Selected_Healthy/Bearing_Fault/Eccentric_Fault_Features_ac2 .mat files, converts per-load feature matrices into a single pandas DataFrame with fault, modality, and load columns, prepares X and y, and encodes the fault labels. It then trains an XGBClassifier with tuned hyperparameters, reports test accuracy and a full classification report, and visualizes the confusion matrix using seaborn.

- **script_xgboost_cur2_ac2.ipynb:** Trains an XGBoost classifier on all features stored in the All_Healthy/Bearing_Fault/Eccentric_Fault_Features.mat files for a chosen sensor folder (cur2 or ac2). The notebook loads the per-load feature matrices into a single pandas DataFrame, normalizes feature names, filters rows by modality, encodes the fault labels, and performs a stratified train–test split. It then trains an XGBClassifier with early stopping, reports test accuracy and a full classification report, and visualizes the confusion matrix.

# Contact
The codes were written by Nurjahan Amin Nuha (nujahan.nuha@aalto.fi)
