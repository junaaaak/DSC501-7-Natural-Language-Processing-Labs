# Natural Language Processing and Language Models — Lab Exercises

NLP 7 BSc DS Honors 2026 (Google Classroom, topic "Lab Exercises/Assignments")

## Contents

- [Lab 1 — Regular Expressions (RegEx)](#lab-1--regular-expressions-regex)
- [Lab 2 — Text EDA](#lab-2--text-eda)
- [Lab 3 — POS and NER](#lab-3--pos-and-ner)
- [Lab 4 — Word Sense Disambiguation](#lab-4--word-sense-disambiguation)
- [Lab 5 — Vectorization](#lab-5--vectorization)
- [Lab 6 — Word2Vec and PMI](#lab-6--word2vec-and-pmi)
- [Lab 7 — Information Retrieval System (TF-IDF)](#lab-7--information-retrieval-system-tf-idf)
- [Lab 8 — IR System Evaluation and Dense Vector (Intro)](#lab-8--ir-system-evaluation-and-dense-vector-intro)
- [Lab 9 — NLP Application (Part A)](#lab-9--nlp-application-part-a)
- [Lab 10 — Creative Text Generation Using Different Prompts](#lab-10--creative-text-generation-using-different-prompts)
- [Class Exercises — NLP Practice Questions](#class-exercises--nlp-practice-questions)
- [Practical Assignment (Units 3, 4 & 5)](#practical-assignment-units-3-4--5)

---

## Lab 1 — Regular Expressions (RegEx)

*Source: LAB1-RegEx.pdf*

### Task1
Write a single Python script that uses a variety of RegEx elements to analyze, validate, and clean a structured string of data.

**Input:**
```
log_data = "USR:alex99 | IP:192.168.1.1 | CODE:XYZ-8832!! | STATUS:retry-3-times"
```

**Expected output**
```
Original Log Data: USR:alex99 | IP:192.168.1.1 | CODE:XYZ-8832!! | STATUS:retry-3-times
1. Character Class Result (Username Letters): alex
2. Quantifier Result (4-Digit Code): ['8832']
3. Anchor Result (Start of String): ['USR']
4. Escape Character Result (Literal Dots): ['.', '.', '.']
5. Substitution Result (Cleaned Log): USR:alex99 | IP:192.168.1.1 | CODE:XYZ-8832 | STATUS:retry-3-times
```

### Task2
Given the text below,

Sample Input: `"The cat and the bat sat on the mat"`

Write RegEx patterns to extract:
- All 3-letter words.
- All words that start with 't'.
- All punctuation marks.

### Task3
Clean the following text so it is ready for machine learning.
1. Remove all Twitter-style mentions (words starting with @).
2. Remove all hashtags (words starting with #).
3. Replace all sequences of multiple exclamation marks (e.g., !!!) with a single period

Sample Input: `"@Charlie check out this new #AI tool! It is amazing!!! Truly revolutionary #tech @TechNews @NLPBlogs"`

### I.
You are working for a marketing agency scouting Instagram and TikTok for creators. The brand only wants to sponsor creators who have dedicated collaboration accounts. These handles always start with an @, contain only lowercase letters, and end strictly with the suffix _collab. Write a RegEx pattern to extract only the valid collaboration handles from this chat log.

| | |
|---|---|
| Sample Input | Hey team, check out @alice_collab for fashion, @Sam_vids_Collab for gaming, and @Bob_collab for food blogging! |
| Expected Output | @alice_collab, @Bob_collab |

### II.
The enemy has intercepted a data packet. The actual secret message is hidden behind a layer of random numbers and symbols. You must write a Python script using `re.findall()` to extract the hidden words and assemble the message.

The Rules:
- The secret words are always placed inside square brackets [...].
- The words only contain lowercase letters.
- There might be numbers or symbols inside the brackets that you need to ignore.

Write a RegEx pattern to extract all the words trapped inside the brackets.

| | |
|---|---|
| Intercepted data packet= | `"728[target]992_alpha_001[is]8832_beta_771[located]4432_gamma_221[at]990_delta_111[base]"` |
| Decoded Output | target is located at base |

**Note:**
- Ensure that the screenshots are clearly visible and represent the intended output.
- Submit a single .pdf/.doc
- Rename the files with your registration number.
- If you have any concerns, you can bring them to our notice by sending a private comment along with the submission.

---

## Lab 2 — Text EDA

*Source: Google Doc attached to "Lab 2" (untitled document)*

### Tasks

**Part A: Data Understanding**
1. Load the dataset.
2. Display the first 5 records.
3. Find the total number of documents/records.
4. Check for missing values.
5. Identify the data type of each column.

**Part B: Text Statistics**

6. Calculate the total number of words in each document.
7. Find the average document length.
8. Find the longest document.
9. Find the shortest document.
10. Calculate the total number of unique words.

**Part C: Text Cleaning**

11. Convert all text to lowercase.
12. Remove punctuation marks.
13. Remove numbers.
14. Remove extra spaces.
15. Remove special characters.

**Part D: Tokenization**

16. Tokenize each document into words.
17. Count the number of tokens in each document.
18. Display tokens for a sample document.

**Part E: Stop Word Analysis**

19. Remove stop words.
20. Compare word counts before and after stop-word removal.
21. List the most common stop words found in the dataset.

**Part F: Frequency Analysis**

22. Find the top 10 most frequent words.
23. Find the top 20 most frequent words.
24. Calculate word frequency distribution.
25. Display the least frequent words

### Q1. EDA of Student Feedback

**Case Study**

A college collected feedback from students about a workshop on Artificial Intelligence. The management wants to identify commonly discussed topics and overall feedback trends.

**Sample Data**
```
The workshop was informative and practical.
The trainer explained concepts clearly.
More hands-on sessions are needed.
The workshop was engaging and useful.
```

**Objectives**
1. Load student feedback.
2. Clean and preprocess text.
3. Count total and unique words.
4. Identify top 10 frequent words.
5. Find average review length.

**Analysis Questions**
- Which words occur most frequently?
- What topics are students discussing?
- Are comments generally short or detailed?

### Q2. Text EDA Using Visualization

**Aim**

To perform exploratory data analysis and visualize word frequencies.

**Dataset**

Movie reviews, tweets, or news articles.

**Tasks**
1. Load dataset.
2. Perform preprocessing.
3. Calculate:
   - Word frequencies
   - Sentence count
   - Average sentence length
4. Generate:
   - Frequency distribution
   - Bar chart
   - Word cloud

---

## Lab 3 — POS and NER

*Source: LAB3-POSandNER.pdf*

### Task1: Count Different POS Categories
Write a Python program to display the total number of:
- Nouns
- Verbs
- Adjectives
- Adverbs

Take a paragraph as input. Present the result in a readable format.

### Task2: POS Analysis of a Wikipedia Article,
Choose a Wikipedia article and determine:
- Total words
- Total nouns
- Total verbs
- Total adjectives
- Most frequent POS tag

### Task3: Named Entity Recognition
Write a Python program that accepts a sentence from the user and displays all named entities with their corresponding labels.

### Task4: NER on a News Article
Perform Named Entity Recognition on a news article and determine:
1. Number of PERSON entities
2. Number of ORGANIZATION entities
3. Number of GPE entities
4. List all detected entities

### Task5
Perform POS tagging and NER on the same paragraph. Compare how POS tags and named entities differ.

---

## Lab 4 — Word Sense Disambiguation

*Source: LAB4-WSD-.pdf*

### Task1: Compare word senses
Write a Python program to determine the meanings of the word "crane" in the following sentences.
1. The crane lifted the heavy machine.
2. The crane flew across the lake.

Display the corresponding definitions.

### Task2: Perform WSD on a paragraph
Write a Python program to perform Word Sense Disambiguation on the following paragraph by identifying the meanings of the ambiguous words.

Example words:
- bank
- bat
- light

Display the identified definitions.

### Task3: Evaluate WSD Accuracy
Select any 5 ambiguous words.

For each word:
- Create a suitable sentence.
- Perform Word Sense Disambiguation.
- Compare the predicted meaning with the expected meaning.
- Calculate the accuracy of the Lesk algorithm.

### Major Task: Word Sense Disambiguation using NLTK
Write a Python program to perform Word Sense Disambiguation (WSD) using the Lesk Algorithm.

The program should:
1. Accept a sentence from the user.
2. Accept an ambiguous word from the user.
3. Determine the correct meaning using the Lesk algorithm.
4. Display:
   - Sentence
   - Ambiguous Word
   - Synset
   - Definition
   - Example Sentence
5. If no suitable sense is found, display an appropriate message.

### Common Ambiguous Words for Practice

| Word | Meaning 1 | Meaning 2 |
|---|---|---|
| Bank | Financial institution | River bank |
| Bat | Mammal | Cricket/Baseball bat |
| Plant | Factory | Living organism |
| Crane | Bird | Machine |
| Bark | Tree covering | Dog sound |
| Seal | Marine animal | Official stamp |
| Spring | Season | Coil |
| Light | Illumination | Not heavy |
| Match | Competition | Matchstick |
| Jam | Fruit preserve | Traffic congestion |
| File | Document | Tool for smoothing |
| Apple | Fruit | Technology company |
| Mouse | Animal | Computer device |
| Ring | Jewelry | Telephone sound |
| Watch | Timepiece | Observe |

---

## Lab 5 — Vectorization

*Source: LAB5-Vectorization.pdf*

### Task1: Vectorization on a Paragraph
Perform vectorization on a real-world text document. Choose a paragraph, news article, or your resume and perform vectorization using CountVectorizer.

Display:
- Total Words
- Vocabulary Size
- Vocabulary
- Vector Matrix
- Matrix Dimensions (Rows × Columns)

Comment on how the paragraph is converted into a numerical representation and how it can be used in machine learning or NLP applications.

### Task2: Demo how TF-IDF gives more importance to important words.
Choose any Wikipedia article. Perform TF-IDF.

Display
- Vocabulary
- TF-IDF Matrix
- Highest TF-IDF Score

### Task3: Perform vectorization on your resume.
Display the following:
1. Vocabulary Size
2. Total Words
3. Vector Matrix

### Major Task: Compare CountVectorizer and TF-IDF
Write a Python program to perform Count Vectorization and TF-IDF Vectorization on the same set of documents.

Display:
1. Vocabulary
2. Count Vector Matrix
3. TF-IDF Matrix

Compare the outputs and identify which words receive higher weights in TF-IDF.

---

## Lab 6 — Word2Vec and PMI

*Source: LAB6- Word2Vec.pdf*

### Task1: Demonstration of Pointwise Mutual Information (PMI) for Word Association
To calculate the PMI score of word pairs from a given paragraph
1. Read the paragraph.
2. Tokenize the paragraph.
3. Generate bigrams.
4. Calculate PMI for each bigram.
5. Display the highest PMI scores.

### Task2: Perform TF-IDF and PMI analysis on the same paragraph and compare the results.
1. Tokenize the paragraph.
2. Apply TF-IDF vectorization.
3. Display the vocabulary.
4. Display the TF-IDF matrix.
5. Generate bigrams.
6. Calculate the PMI score for each bigram.
7. Identify the top five TF-IDF words.
8. Identify the top five PMI word pairs.
9. Compare the significance of the results.

### Task3: Word Similarity Using Word2Vec
Calculate semantic similarity between words using Word2Vec
1. Train the model.
2. Select two words.
3. Calculate similarity.
4. Display the similarity score.
5. Compare multiple word pairs.

### Task4: Word2Vec Using a Custom Paragraph
Train a Word2Vec model using a user-provided paragraph.
1. Read a paragraph.
2. Tokenize the paragraph.
3. Train the model.
4. Display vocabulary.
5. Display vocabulary size.
6. Display vectors.
7. Find similar words.

### Major Task: Compare TF-IDF, PMI, and Word2Vec
Compare three NLP techniques on the same paragraph.
1. Read a paragraph.
2. Perform TF-IDF vectorization.
3. Display the TF-IDF matrix.
4. Train a Word2Vec model.
5. Display the word vectors.
6. Find similar words using Word2Vec.
7. Generate bigrams.
8. Calculate PMI.
9. Display the top PMI pairs.
10. Compare TF-IDF, PMI, and Word2Vec.

---

## Lab 7 — Information Retrieval System (TF-IDF)

*Source: LAB7-INFO_RET.pdf*

### Task1: Build an IR system for 10 documents.
Retrieve the Top 3 most relevant documents for a given query.

### Task2: Compare retrieval results
- Before removing stop words
- After removing stop words

### Task3
Given the following two document vectors, calculate the Cosine Similarity between the documents and determine how similar they are.

Documents:
```
D1 = [2,1,0,2]
D2 = [1,2,0,1]
```
1. Dot product of D1 and D2.
2. Magnitude (length) of both vectors.
3. Cosine similarity score.
4. Interpret the result.

### Task4
Given two document vectors, calculate the Euclidean Distance between them and determine the similarity between the documents.
```
D1 = [3,4,5,2]
D2 = [1,2,4,1]
```
1. Difference between corresponding vector elements.
2. Square of differences.
3. Sum of squared differences.
4. Euclidean distance.

### Major Task: Design and Implement a Search Engine using TF-IDF
To develop a simple search engine that accepts a collection of text documents, processes them using the TF-IDF technique, and retrieves the most relevant documents based on a user's search query.
1. Collect multiple text documents.
2. Preprocess the documents:
   - Convert text to lowercase.
   - Remove punctuation.
   - Remove stop words.
3. Convert documents into TF-IDF vectors.
4. Accept a search query from the user.
5. Convert the query into a TF-IDF vector using the same vocabulary.
6. Calculate the cosine similarity between the query and each document.
7. Rank the documents in descending order of similarity.
8. Display the most relevant documents.

---

## Lab 8 — IR System Evaluation and Dense Vector (Intro)

*Source: LAB8-Metrics and Dense Vector Part 1 INFO_RET_pdf*

### Task1
Write a Python program to evaluate the performance of an Information Retrieval system using Accuracy, Precision, Recall, and F1-score.

Consider the following values:
```
TP = 45
TN = 130
FP = 15
FN = 10
```
Your program should:
1. Calculate Accuracy.
2. Calculate Precision.
3. Calculate Recall.
4. Calculate F1-score.
5. Display all four values with appropriate labels.

### Task 2
Write a Python program to compare two Information Retrieval systems using Accuracy, Precision, Recall, and F1-score.

Use:
```
System A: TP=80, TN=860, FP=20, FN=40
System B: TP=70, TN=870, FP=10, FN=50
```
1. Calculate all four measures for both systems.
2. Display the results in a comparison table.
3. Determine the system with the higher F1-score.
4. Determine which system has better Precision and Recall.
5. Print a final recommendation based on the F1-score.

### Task3
Demonstrate an Information Retrieval system using dense vectors.

Given three documents:
```
D1: Machine learning is useful
D2: Deep learning is powerful
D3: Cricket is a popular sport
QUERY: Machine learning
```
1. Generate dense vector representations using Word2Vec.
2. Generate a dense vector for the query.
3. Calculate Cosine Similarity between the query and each document.
4. Rank the documents according to similarity.
5. Identify the most relevant document.

### Major Task
Develop and evaluate a dense-vector-based Information Retrieval system.

Use at least 10 documents from any domain such as:
- Cybersecurity
- Sports
- Healthcare
- Education
- Artificial Intelligence

1. Generate dense document embeddings.
2. Generate a query embedding.
3. Calculate Cosine Similarity.
4. Rank the documents.
5. Display the Top-3 relevant documents.
6. Explain why the top-ranked document is more relevant than the others.

---

## Lab 9 — NLP Application (Part A)

*Source: LAB9-NLP Application Part A.pdf, plus the attached application list (Sentiment Analysis – classify text.txt)*

### Major Task
Choose an application from the list or any desired application in NLP of your choice. Implement a basic NLP application using Python and an NLP library such as NLTK, spaCy, or Transformers.

a. Identify the NLP problem and its application.
b. Collect or select a suitable dataset.
c. Perform text preprocessing such as tokenization, stop-word removal, stemming/lemmatization where appropriate.
d. Implement the NLP application using Python and suitable libraries/models.
e. Test the application using new/unseen text.
f. Display the results clearly.
g. Evaluate the performance using appropriate metrics.
h. Discuss limitations of the implemented system.
i. Suggest possible improvements or real-world applications.

**Expected Output:**
1. Working NLP application
2. Input text/document processing
3. Preprocessed text
4. NLP model/technique output
5. Final prediction or analysis
6. Sample test results
7. Performance evaluation metrics
8. Result visualization, where applicable
9. Accuracy/error analysis
10. Observations and limitations

### List of applications (attached .txt file)
- Sentiment Analysis – classify text as positive, negative, or neutral.
- Spam Detection – classify messages/emails as spam or legitimate.
- Text Classification – classify documents into predefined categories.
- Named Entity Recognition (NER) – identify people, organizations, locations, dates, etc.
- Part-of-Speech (POS) Tagging – identify grammatical categories of words.
- Text Summarization – generate a concise summary of a document.
- Question Answering System – answer questions based on a given passage.
- Text Generation – generate stories, paragraphs, or other text using a language model.
- Language Detection – identify the language of a given text.
- Machine Translation – translate text from one language to another.
- Keyword Extraction – identify important keywords or phrases from documents.
- Topic Classification – categorize documents according to their topics.
- News Article Categorization – classify news articles into categories such as sports, politics, technology, etc.
- Fake News Detection – classify news content as potentially genuine or misleading.
- Plagiarism/Similarity Detection – identify similarity between two or more text documents.
- Text Autocomplete – predict and suggest the next word or phrase.
- Grammar Error Detection – identify grammatical errors in sentences.
- Chatbot – develop a basic conversational chatbot for a specific domain.
- Emotion Detection – identify emotions such as happiness, anger, sadness, fear, or surprise from text.
- Resume/CV Information Extraction – extract skills, qualifications, education, experience, and other relevant information from resumes.
- Text Paraphrasing
- Product Review Analysis
- Customer Feedback Analysis
- Intent Detection for Chatbots
- Toxic/Abusive Language Detection
- Document Similarity Analysis
- Search Query Classification
- FAQ Question Matching
- Email Intent Classification
- Automatic Essay Evaluation

---

## Lab 10 — Creative Text Generation Using Different Prompts

*Source: LAB 10- Prompt Engineering.pdf*

### Task1: Story Generation

**Prompt 1: Basic Prompt**

Observation
- Simple story
- Few details
- No specific tone
- Limited creativity
- General characters and situation

**Prompt 2 – Specific Prompt**

Observation
- More humorous
- Specific topic
- Better character and situation
- More engaging than Prompt 1

**Prompt 3 – Role-Based and Constrained Prompt**

### Task2: Poetry Generation
- Prompt 1 – Basic Prompt
- Prompt 2 – Creative Prompt
- Prompt 3 – Detailed Prompt

### Task3: Comparison of Results

Comparison Criteria
- Relevance
- Creativity
- Coherence
- Clarity
- Prompt Adherence
- Structure
- Style/Tone
- Overall Quality

Students should assign their own scores (out of 5 each) based on the actual outputs generated during the experiment. Prompt 1, Prompt 2 and Prompt 3

### Major Task:

**Task A)** You must generate an AI response using a basic prompt and then improve it using the SMART framework.

"Explain Artificial Intelligence and NLP."

Rewrite the prompt using:
- S – Specific
- M – Measurable
- A – Achievable
- R – Relevant
- T – Target-oriented

**Task B)** Improve the following prompt using SMART:

"Write a story about a student."

**Task C) Student Challenge**

Choose ONE topic:
- Explain Machine Learning
- Write a poem about examinations
- Explain Cybersecurity
- Write a story about college life
- Explain Blockchain and NLP
- Create a quiz on NLP and Python

Create a SMART + Role prompt, generate the output, and evaluate it.

**Expected Result**

Demonstrate that a clear, specific, measurable, achievable, relevant and target-oriented prompt, along with an appropriate role, generally provides a more controlled and useful output than a vague prompt.

**Expected Submission should contain the following**
- Prompt 1 + Output
- Prompt 2 + Output
- Prompt 3 + Output
- Comparison table
- Result/Observation

---

## Class Exercises — NLP Practice Questions

*Source: NLP Practice exercises.pdf ("CLASS EXERCISES: NATURAL LANGUAGE PROCESSING AND LANGUAGE MODELS")*

**NLP Sample Questions – Practice Qs**

1. Write a program to identify all occurrences of a given word using `\b` and demonstrate the difference between whole-word and partial-word matching
2. Implement Named Entity Recognition (NER) using NLTK and identify persons, organizations, locations, dates, and other entities.
3. Use WordNet to find the synonyms, antonyms, hypernyms, and hyponyms of any five words.
4. Implement a program to calculate Euclidean distance and cosine similarity between two document vectors. Analyze the difference.
5. Develop a program that accepts a paragraph and reports:
   - Number of words
   - Number of unique words
   - Most frequent words
   - Number of nouns
   - Number of verbs
   - Number of named entities
6. Build a simple TF-IDF-based Information Retrieval system that accepts a user query and retrieves the most relevant document from a collection.
7. Calculate Precision, Recall and F1-score for an Information Retrieval system using a given set of relevant and retrieved documents.
8. Create a small retrieval-based Question Answering system that retrieves the most relevant document or paragraph for a user question.

---

## Practical Assignment (Units 3, 4 & 5)

*Source: Practical Assignment .pdf ("NLP application and Vectorization")*

1. Choose any domain of your interest (e.g., sports, education, movies, technology, healthcare, travel). Build a Word2Vec model using a suitable text corpus. For at least 5 selected words, identify semantically similar words and analyze the results.
2. Develop a simple Information Retrieval system using TF-IDF. Create a collection of at least 5 documents based on a topic of your choice. Allow the user to enter a query and retrieve the top 3 most relevant documents. Display the similarity scores and explain why the retrieved documents are relevant.
3. Create a semantic search application using dense vector representations. Select any topic and prepare at least 5 documents and 3 user queries. Retrieve the most semantically relevant document for each query and compare the results with keyword-based matching.
4. Select any creative task of your choice, such as a story, poem, advertisement, dialogue, travel plan, product description, or educational content. Design at least three different prompts for the same task and use an SLM or LLM to generate responses. Compare the outputs based on relevance, creativity, clarity, completeness, and adherence to the prompt. Identify which prompt is most effective and justify your answer.

**Major Task:**

5. Develop an NLP application of your choice using any technique covered in the syllabus. The application may be related to text classification, sentiment analysis, spelling correction, named entity recognition, text similarity, information retrieval, or another suitable NLP task. Demonstrate the working of the application using sample inputs, display the outputs, and explain its usefulness.
