# 🛍️ Topic Analysis of Clothing Reviews with Embeddings

Analyze customer feedback from an e-commerce dataset using **OpenAI embeddings**, **t-SNE visualization**, and **semantic similarity search**.  
This project is part of my portfolio course, showcasing practical applications of **NLP and embeddings** in real-world business contexts.

---

## 📖 Project Description

In the competitive world of e-commerce, understanding customer feedback is vital for business success.  
This project focuses on analyzing reviews from the **Women's Clothing E-Commerce Reviews dataset**.  

The goals are:
- Extract embeddings from customer reviews using OpenAI’s API  
- Visualize review clusters with **t-SNE**  
- Categorize reviews into key topics: *quality, fit, style, comfort*  
- Perform similarity search using **ChromaDB** for personalized recommendations  

---

## 📂 Dataset
- **File**: `womens_clothing_e-commerce_reviews.csv`  
- **Column Used**: `Review Text` — textual customer feedback  

---

## ⚙️ Steps Implemented

1. **Data Cleaning**  
   - Removed null/empty rows  
   - Preprocessed text  

2. **Embeddings**  
   - Generated embeddings using `text-embedding-3-small` via OpenAI API  
   - Stored them in `embeddings`  

3. **Dimensionality Reduction & Visualization**  
   - Applied **t-SNE** to reduce embeddings into 2D space  
   - Plotted review clusters  

4. **Topic Categorization**  
   - Defined topic prompts (*quality, fit, style, comfort*)  
   - Assigned reviews to nearest topic based on cosine similarity  

5. **Similarity Search**  
   - Stored reviews in **ChromaDB**  
   - Queried the top-3 most similar reviews to  
     *"Absolutely wonderful - silky and sexy and comfortable"*  

---

## 📊 Key Variables in Notebook
- `embeddings` → list of embedding vectors  
- `embeddings_2d` → 2D numpy array for plotting  
- `reviews_emb` → aligned subset DataFrame with topics  
- `most_similar_reviews` → 3 most similar reviews to a query  

---

## 🚀 Example Outputs

### Topic Distribution
```text
comfort    400+
style      250+
fit        200+
quality    150+
```

### Similarity Search
**Query:**  
> Absolutely wonderful - silky and sexy and comfortable  

**Most similar reviews:**  
- "This dress is soft and comfortable to wear..."  
- "Fabric feels silky and fits really well..."  
- "Very stylish yet super comfy..."  

---

## 🛠️ Installation

```bash
# Clone the repo
git clone https://github.com/tahami04/Topic-Analysis-of-Clothing-Reviews-Topic-Analysis-with-Embeddings.git
cd clothing-reviews-topic-analysis

# Create environment (optional)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

---

## 📦 Requirements

```txt
openai>=1.0.0
pandas
numpy
scikit-learn
matplotlib
chromadb==0.4.17
pysqlite3-binary==0.5.2
```

---

## 🔑 API Key Setup
Make sure your OpenAI API key is available as an environment variable:

```bash
export OPENAI_API_KEY="your-key-here"   # macOS/Linux
set OPENAI_API_KEY=your-key-here        # Windows (CMD)
```

---

## 📌 Notes
- The dataset file is publicly available on Kaggle: [Women’s Clothing E-Commerce Reviews](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews)  
- If licensing is a concern, you can `.gitignore` the CSV and provide a download link instead.  

---

✍️ **Author:** Tahami Ahmad  
📂 Portfolio Project: *Topic Analysis of Clothing Reviews with Embeddings*  
