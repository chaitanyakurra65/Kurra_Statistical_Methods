
# Statistical Methods<br>

**Student Name:** Chaitanya Kurra<br>
**Course:** CIS 5663 – Statistical Methods<br>
**University:** Southwest Baptist University<br>

## Portfolio Overview<br>

Welcome to my Statistical Methods learning portfolio. This repository presents seven hands-on projects that I completed throughout this course. These projects demonstrate my understanding of statistical analysis, data preprocessing, visualization, predictive modeling, and machine learning using Python and Google Colab. Through these assignments, I gained practical experience in applying statistical concepts to problems related to public data analysis, financial risk assessment, housing price prediction, e-commerce experiments, and customer segmentation.<br>

## Reflection<br>

### What I Learned Throughout the Course<br>

Throughout this course, I developed a better understanding of how statistical methods and machine learning techniques can be applied to solve practical data science problems. In the first project, I performed exploratory data analysis using the 2007 United States state crime dataset. I learned how to calculate the mean, median, trimmed mean, weighted mean, standard deviation, interquartile range, and median absolute deviation. Creating boxplots, histograms, and density plots helped me understand data distributions and identify unusual observations. This project taught me that relying on a single statistical measure may not provide a complete understanding of a dataset.<br>

In the second and third projects, I explored sampling distributions, bootstrap resampling, confidence intervals, and statistical significance testing. Using LendingClub income data, I generated 1,000 bootstrap samples to estimate the standard error and construct a 90% confidence interval. I also conducted a permutation test involving 10,000 simulations to compare conversion rates between two pricing groups in an e-commerce experiment. The resulting p-value of 0.6753 helped me understand why an observed difference does not necessarily indicate statistical significance. These projects improved my ability to interpret uncertainty and make evidence-based decisions instead of relying only on observed numerical differences.<br>

The regression and classification projects introduced me to supervised machine learning. I developed simple and multiple linear regression models using King County housing data and compared their performance using RMSE and R-squared. I also examined residual plots, heteroskedasticity, and relationships between predictor variables. In the classification project, I worked with Naive Bayes and Logistic Regression models using a synthetic lending dataset. One important lesson was that accuracy alone can be misleading when working with imbalanced data. My Naive Bayes model achieved approximately 84.6% accuracy but failed to identify actual loan defaults. Applying class weighting to Logistic Regression improved default recall to approximately 71.4%, demonstrating the importance of selecting evaluation metrics that match the business objective.<br>

In the final two projects, I explored ensemble learning and unsupervised learning. I implemented Random Forest and XGBoost classifiers and learned how hyperparameter tuning, cross-validation, regularization, and feature importance influence model performance. I also learned the difference between bagging and boosting and how these techniques address different modeling challenges. In the unsupervised learning project, I applied feature standardization, Principal Component Analysis (PCA), and K-Means clustering to identify customer segments. Unlike supervised learning, which uses known target outcomes, unsupervised learning helps discover patterns within unlabeled data. This project demonstrated how dimensionality reduction and clustering can support customer analysis and business decision-making.<br>

### Skills I Developed<br>

Throughout these seven projects, I improved my Python programming and statistical analysis skills. Working with Google Colab allowed me to organize my code into logical sections, execute statistical calculations, create visualizations, and document my findings. I gained practical experience using Python libraries such as NumPy, pandas, SciPy, Matplotlib, Seaborn, Statsmodels, Scikit-learn, and XGBoost. I also developed a stronger understanding of data preparation techniques, including handling missing values, filtering datasets, encoding categorical variables, standardizing numerical features, and managing imbalanced datasets.<br>

Another important skill I developed was model evaluation and interpretation. I learned to use different evaluation metrics depending on the type of problem, including RMSE, R-squared, accuracy, precision, recall, and ROC-AUC. I gained experience in using cross-validation, adjusting hyperparameters, interpreting regression coefficients, examining feature importance, and identifying potential overfitting. These assignments also improved my ability to communicate technical findings through meaningful visualizations and written explanations. I now understand that developing a machine learning model involves much more than simply writing code and generating predictions.<br>

### Preparation for Real-World Data Science Tasks<br>

The projects completed during this course helped me understand how statistical methods can support practical business decisions. For example, exploratory data analysis can help organizations understand historical trends and identify unusual patterns. Statistical experiments and significance testing can support decisions related to pricing strategies, marketing campaigns, and product improvements. Regression models can be applied to housing price estimation, sales forecasting, and other numerical prediction problems. Classification models can support financial risk assessment, fraud detection, and customer behavior prediction.<br>

The ensemble learning and customer segmentation projects were particularly useful because they demonstrated how machine learning can address more complex business problems. Random Forest and XGBoost can help organizations evaluate predictive performance and identify influential variables, while PCA and K-Means clustering can help discover customer groups for targeted marketing and retention strategies. Although some of my projects used synthetic datasets, they provided a useful environment for practicing techniques that can later be applied to real business data. These experiences have prepared me to approach future data science projects with greater attention to data quality, model reliability, reproducibility, and business requirements.<br>

### How Artificial Intelligence Supported My Learning<br>

Generative AI was a helpful learning resource throughout this course. I primarily used Google Gemini to assist with writing and organizing Python code, debugging errors, understanding statistical formulas, and interpreting machine learning results. During the bootstrap resampling and permutation testing projects, Gemini helped me understand the difference between sampling with replacement and shuffling without replacement. It also helped clarify the interpretation of confidence intervals, standard errors, and p-values.<br>

In the regression project, Gemini assisted me with dataset-loading issues, regression diagnostics, and understanding why certain predictor variables produced unexpected coefficients. In the classification and ensemble learning projects, I used AI to help design synthetic lending datasets, understand class imbalance, interpret odds ratios, structure cross-validation loops, and improve model visualizations. For the unsupervised learning project, Gemini helped me understand PCA loadings, feature standardization, scree plots, and the implementation of K-Means clustering. These explanations helped me connect statistical theory with practical programming tasks.<br>

### Limitations of Artificial Intelligence in My Learning<br>

Although artificial intelligence was helpful, I also recognized that depending too much on AI-generated solutions could negatively affect my independent problem-solving and programming skills. AI can provide complicated code that may be difficult to understand without reviewing each step carefully. It can also produce explanations that sound correct but may not fully match the actual dataset, statistical assumptions, or model outputs. Simply copying an AI-generated solution would not help me develop a strong understanding of statistical methods.<br>

To reduce these limitations, I reviewed the suggested code, examined the generated results, and compared the explanations with the concepts covered in the course. I learned that statistical conclusions must be supported by actual calculations and evidence rather than accepted solely because an AI tool provides them. Moving forward, I plan to attempt problems independently before requesting AI assistance. I want to use artificial intelligence as a supporting learning resource while continuing to strengthen my own programming, analytical thinking, and decision-making abilities.<br>

## AI Statement<br>

I used Google Gemini as a generative AI assistant to support my learning and the completion of several projects throughout this course. I used it to help write and organize Python code, identify and resolve programming errors, clarify statistical concepts, and improve data visualizations. Gemini assisted me with bootstrap resampling, permutation testing, regression diagnostics, synthetic dataset generation, classification metrics, hyperparameter tuning, PCA, and K-Means clustering. I reviewed the suggested solutions, checked the calculated results, and interpreted the outputs based on my understanding of the course material. AI served as a programming assistant and educational resource rather than a replacement for independent learning. I take responsibility for the final code, statistical interpretations, and conclusions presented in my portfolio.<br>

## Projects Completed in This Course<br>

### Project 1: Exploratory Data Analysis<br>

- Analyzed the 2007 United States state crime dataset.<br>
- Calculated measures of location and variability.<br>
- Compared weighted and unweighted statistical measures.<br>
- Created boxplots, histograms, and density plots.<br>
- Examined the influence of extreme values on statistical summaries.<br>

### Project 2: Data and Sampling Distributions<br>

- Analyzed LendingClub applicant income data.<br>
- Selected an initial random sample of 20 observations.<br>
- Generated 1,000 bootstrap resamples.<br>
- Estimated the standard error and constructed a 90% confidence interval.<br>
- Used histograms and Normal QQ plots to examine data distributions.<br>

### Project 3: Statistical Experiments and Significance Testing<br>

- Analyzed an e-commerce pricing A/B experiment.<br>
- Calculated conversion rates for two pricing groups.<br>
- Formulated null and alternative hypotheses.<br>
- Conducted a two-sided permutation test using 10,000 simulations.<br>
- Interpreted statistical significance and business implications.<br>

### Project 4: Regression and Prediction<br>

- Analyzed the King County housing dataset.<br>
- Developed simple and multiple linear regression models.<br>
- Evaluated model performance using RMSE and R-squared.<br>
- Interpreted regression coefficients and predictor relationships.<br>
- Examined residual plots, heteroskedasticity, and nonlinearity.<br>

### Project 5: Classification<br>

- Created and preprocessed a synthetic lending dataset.<br>
- Implemented Naive Bayes and Logistic Regression models.<br>
- Applied median imputation and one-hot encoding.<br>
- Addressed class imbalance using class weighting.<br>
- Compared accuracy, precision, recall, and ROC-AUC.<br>

### Project 6: Statistical Machine Learning<br>

- Implemented Random Forest and XGBoost classifiers.<br>
- Applied five-fold cross-validation for hyperparameter selection.<br>
- Explored bagging, boosting, and regularization.<br>
- Examined feature importance and model learning curves.<br>
- Compared ensemble models using AUC and recall.<br>

### Project 7: Unsupervised Learning<br>

- Applied Z-score standardization to customer data.<br>
- Implemented Principal Component Analysis (PCA).<br>
- Examined explained variance and principal component loadings.<br>
- Applied K-Means clustering and evaluated cluster sizes using inertia.<br>
- Visualized customer segments and interpreted their business characteristics.<br>

## Technical Skills and Tools<br>

- Python Programming<br>
- Google Colab and Jupyter Notebooks<br>
- NumPy and pandas<br>
- Matplotlib and Seaborn<br>
- SciPy and Statsmodels<br>
- Scikit-learn and XGBoost<br>
- Exploratory Data Analysis<br>
- Statistical Hypothesis Testing<br>
- Regression and Classification<br>
- Ensemble Learning<br>
- Hyperparameter Tuning and Cross-Validation<br>
- Dimensionality Reduction and Clustering<br>
- Generative AI-Assisted Learning<br>

## Link to the Project Notebooks<br>

All seven project notebooks are organized in my Google Drive portfolio folder. The notebooks contain Python implementations, statistical calculations, visualizations, model evaluations, and project conclusions.<br>

[Access All Statistical Methods Project Notebooks on Google Drive](https://drive.google.com/drive/folders/1nrcV2-nU4mBlgJWasrfgi1d0-OJ8docc?usp=sharing)<br>

## Conclusion<br>

Completing this Statistical Methods course has strengthened my foundation in statistics, data science, and machine learning. Each project provided an opportunity to apply theoretical concepts through practical programming exercises. I gained confidence in preparing datasets, selecting appropriate statistical techniques, evaluating machine learning models, and interpreting results in a business context. This portfolio represents my learning progress and the technical skills I developed throughout the course. I look forward to applying these skills to future academic projects, professional opportunities, and real-world data science challenges.<br>
