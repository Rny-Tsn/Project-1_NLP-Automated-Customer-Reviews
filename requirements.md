##### **TASK 1: Build a model for Sentiment Analysis**

* **Goal**: Classify customer reviews into positive, negative, or neutral categories to help the company improve its products and services.
* **Task**: Develop, train, and evaluate a supervised multi-class classification model to classify the textual content of customer reviews as positive, negative, or neutral.


###### **Mapping Star Ratings to Sentiment Classes:**

Since the dataset contains star ratings (1 to 5), you should map them to three sentiment classes as follows:

Star Rating	    Sentiment Class
1 - 2		        Negative
3		            Neutral
4 - 5		        Positive

This is a simple approach, but you are encouraged to experiment with different mappings!


###### **Some options:**

You can tackle this with either traditional NLP methods or pretrained transformer models:

* **Traditional NLP**: Use traditional NLP techniques for feature extraction (e.g., BoW, TF-IDF...) + a classifier (e.g., logistic regression, SVM, naive Bayes) trained from scratch.
* **Pretrained Transformers**: Use a pretrained transformer-based model to leverage powerful language representations, typically via fine-tuning rather than training from scratch.


###### **Suggested Pretrained Models:**

If you decide to use a pretrained model, here are some options:

* *distilbert-base-uncased* – Lightweight and fast, ideal for limited resources.
* *bert-base-uncased* – A strong general-purpose model for sentiment analysis.
* *roberta-base* – More robust to nuanced sentiment variations.
* *nlptown/bert-base-multilingual-uncased-sentiment* – Handles multiple languages, useful for diverse datasets.
* *cardiffnlp/twitter-roberta-base-sentiment* – Optimized for short texts like social media reviews.

Explore models on Hugging Face and experiment with fine-tuning to improve accuracy.


###### **Model Evaluation:**

Evaluate the model's performance on a separate test dataset using various evaluation metrics:

* Accuracy: Percentage of correctly classified instances.
* Precision: Proportion of true positive predictions among all positive predictions.
* Recall: Proportion of true positive predictions among all actual positive instances.
* F1-score: Harmonic mean of precision and recall.
* Calculate the confusion matrix to analyze model's performance across different classes.


###### **Results:**

Summarize the performance of your model on the held-out test dataset using both quantitative metrics and visual analysis.

* Report the overall accuracy: Show the percentage of correctly classified test samples (X%).
* Analyze classification performance: Present precision, recall, and F1-score for each sentiment class to provide insights into the model’s performance:

  * Class 1: Precision = X%, Recall = X%, F1-score = X%
  * Class 2: Precision = X%, Recall = X%, F1-score = X%
  * Class 3: Precision = X%, Recall = X%, F1-score = X%
* Generate and interpret the confusion matrix: Include both a table and a visual representation to highlight correct predictions, misclassifications, and class-specific performance.



##### **TASK 2: Build a model for Product Category Clustering**

* **Goal**: Simplify the dataset by clustering product categories into 4-6 meta-categories.
* **Task**: Develop and apply an unsupervised clustering model to group product reviews into 4–6 meaningful meta-categories based on similarities in their textual content and product characteristics.
* **Notes**:

  * Analyze the dataset in depth to determine the most appropriate categories.
  * After applying clustering, you can analyze the characteristics of each cluster (e.g., keywords, products, and reviews) and assign meaningful names to the identified groups to improve interpretability. For example:

    * Ebook readers
    * Batteries
    * Accessories (keyboards, laptop stands, etc.)
    * Non-electronics (Nespresso pods, pet carriers, etc.)



##### **TASK 3: Generate a summary for each product category using Generative AI**

* **Goal**: Generate a summary with the reviews for each category.
* **Task**: Create a model that generates a short article (like a blog post) for each of the product categories you created in the previous step.


###### **Example Format:**

For the summary of each category, you can include:

* **Top 3 products** and key differences between them.
* **Top complaints** for each of those products.
* **Worst product in the category** and why it should be avoided.

This is just an example. You can get more ideas from other consumer Reviews websites, Amazon, The Verge, The Wirecutter, etc.


###### **Some options:**

* You can use Pretrained Generative Models like T5, or BART for generating coherent and well-structured summaries. These models excel at tasks like summarization and text generation, and can be fine-tuned to produce high-quality outputs based on the extracted insights from reviews.
* You can also explore other Transformer-based models available on platforms like Hugging Face. Fine-tuning any of these pre-trained models on your specific dataset could further improve the relevance and quality of the generated summaries.
* Another option is to use a proprietary LLM API (e.g., the OpenAI API) to generate the summaries, which can produce high-quality results. We'll explore this approach later in the course. For now, we encourage you to first experiment with a pretrained model that you can run and adapt yourself.


###### **Recommendations:**

* If you use a pretrained model, start with the smallest versions of popular models (llama, mistral, ...). Choose a small model that you can fine tune and run fast inference on. Anywhere between 1B-8B parameters should be fine, do not go larger.
* Work on the prompt for the summarizer by experimenting with multiple prompt variants and evaluating their performance. If prompt engineering alone does not achieve the desired quality, consider fine-tuning the model for this specific task to improve accuracy and consistency.



##### **TASK 4: Deploy the Sentiment Analysis Model**

Now it's time to make your model usable by others. Deploy the sentiment classifier from Task 1 as a simple web app that anyone can try.

* **Goals**:

  * Build and deploy a working web application where users can enter a customer review and receive a sentiment prediction.
  * Practice researching and solving problems on your own. In real-world projects, you will often need to work with tools and technologies that you haven't used before. Learning how to find the information you need and figure things out is an important skill for an AI Engineer.
* **Tasks**:

  * Build a simple interface where a user can enter the text of a review and receive a predicted sentiment (positive, negative, or neutral), ideally with confidence scores for each class.
  * Deploy the application so that it is accessible through a public URL.


###### **Recommended option: Streamlit + Hugging Face Spaces**

* *Streamlit* allows you to build interactive Python web applications with relatively little code, making it a good choice for turning your machine learning model into a simple user-facing application.
* *Hugging Face Spaces* provides a convenient way to host and publicly share your application.

Together, they provide a simple way to deploy your sentiment analysis model without managing your own server.


###### **Notes:**

* For this task you'll need to do your own research. Documentation and tutorials for both Streamlit and Hugging Face Spaces are plentiful.
* If you prefer, you can use other tools or deployment approaches (e.g., Streamlit + Streamlit Community Cloud, Gradio, etc.), as long as your application is publicly accessible. We'll explore other deployment options later in the course.



##### **Deliverables**

A GitHub repository containing:

* **Source code and/or Jupyter notebooks** for all completed tasks and bonuses, including your analysis, models, experiments, and results.
* **A README.md** file with:

  * A brief description of the project.
  * Results and key findings.
  * A link to the deployed application (i.e., the URL where users can try your deployed model or app).
