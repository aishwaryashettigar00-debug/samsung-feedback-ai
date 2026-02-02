# Samsung Customer Feedback AI Clustering - Streamlit App

## 🚀 Live Demo Application

This is an interactive web application for analyzing Samsung customer feedback using AI-powered semantic clustering.

## 📋 Features

- ✅ Real-time feedback analysis
- ✅ 6 AI-generated clusters based on semantic similarity
- ✅ Interactive visualizations with Plotly
- ✅ Business insights and recommendations
- ✅ Priority-based action items

## 🛠️ Local Deployment

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Installation Steps

1. **Install Dependencies**
```bash
pip install -r requirements.txt
```

2. **Run the Application**
```bash
streamlit run app.py
```

3. **Access the App**
- Open your browser and go to: `http://localhost:8501`

## ☁️ Cloud Deployment Options

### Option 1: Streamlit Community Cloud (RECOMMENDED - FREE)

1. **Push to GitHub**
   - Create a new GitHub repository
   - Upload `app.py` and `requirements.txt`

2. **Deploy on Streamlit Cloud**
   - Go to https://streamlit.io/cloud
   - Sign in with GitHub
   - Click "New app"
   - Select your repository
   - Set main file: `app.py`
   - Click "Deploy"
   - You'll get a public URL like: `https://your-app-name.streamlit.app`

**Deployment Time:** 2-3 minutes  
**Cost:** FREE  
**URL:** Permanent public link

### Option 2: Hugging Face Spaces

1. **Create Space**
   - Go to https://huggingface.co/spaces
   - Click "Create new Space"
   - Select "Streamlit" as SDK
   - Upload `app.py` and `requirements.txt`

2. **Access**
   - You'll get URL: `https://huggingface.co/spaces/[username]/[space-name]`

**Cost:** FREE

### Option 3: Google Colab (Quick Demo)

1. **Install Streamlit in Colab**
```python
!pip install streamlit pyngrok
```

2. **Create app.py file**
```python
%%writefile app.py
[paste app.py content]
```

3. **Run with Ngrok**
```python
from pyngrok import ngrok
import subprocess

# Start streamlit
subprocess.Popen(["streamlit", "run", "app.py"])

# Create public URL
public_url = ngrok.connect(8501)
print(f"App URL: {public_url}")
```

**Note:** URL expires when Colab session ends

## 📊 Analysis Results Summary

- **Total Feedback:** 10,000 customer reviews
- **Products:** 43 Samsung products
- **Clusters:** 6 semantic clusters
- **Model:** all-MiniLM-L6-v2 (Sentence Transformers)
- **Method:** K-Means clustering with PCA visualization

### Cluster Distribution
- Cluster 0 (Performance): 12.94%
- Cluster 1 (Positive): 12.23%
- Cluster 2 (Battery): 24.84%
- Cluster 3 (Features): 12.95%
- Cluster 4 (UI/UX): 12.68%
- Cluster 5 (Camera): 24.36%

## 🎯 Use Cases

1. **Product Managers:** Identify priority features
2. **Customer Support:** Understand common issues
3. **Marketing Teams:** Highlight positive feedback
4. **Engineering Teams:** Track technical issues

## 📱 Sample Feedback to Test

Try these in the app:

1. **Performance Issue:**
   "The Galaxy S24 app freezes frequently when switching between apps"

2. **Battery Issue:**
   "Battery drains way too fast on my Galaxy Watch 6"

3. **Positive Feedback:**
   "Love the camera quality on Galaxy S24 Ultra!"

4. **Feature Request:**
   "The Galaxy Buds need automatic device switching"

5. **UI/UX:**
   "The interface on the Galaxy Tab is confusing"

## 🔧 Troubleshooting

**If model download is slow:**
- The sentence-transformers model (~90MB) downloads on first run
- Subsequent runs use cached model

**If port 8501 is busy:**
```bash
streamlit run app.py --server.port 8502
```

## 📄 Project Structure

```
├── app.py                 # Main Streamlit application
├── requirements.txt       # Python dependencies
└── README.md             # This file
```

## 🎓 Academic Context

This project demonstrates:
- Semantic text embeddings for business intelligence
- Unsupervised machine learning (K-Means clustering)
- Dimensionality reduction (PCA)
- Data-driven product strategy
- Real-time AI inference

## 📧 Support

For issues or questions about deployment, refer to:
- Streamlit docs: https://docs.streamlit.io
- Sentence Transformers: https://www.sbert.net

---

**Built with ❤️ for AI in Business course**  
**Model:** Sentence Transformers | **Framework:** Streamlit | **ML:** scikit-learn
