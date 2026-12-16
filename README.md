
# 🧠 KnowledgeGap AI
### Intelligent Understanding Assessment System

An LLM-powered educational assessment application that identifies conceptual knowledge gaps, detects misconceptions, evaluates student understanding, and generates personalized learning roadmaps.

## Problem Statement

Traditional learning assessments often focus on marks rather than identifying why a student struggles with a particular concept. Students may believe they understand a topic while holding misconceptions or having incomplete conceptual knowledge.

KnowledgeGap AI addresses this problem by analyzing student explanations, generating targeted assessment questions, evaluating responses, and recommending personalized learning activities.

## Key Features

- Intelligent knowledge analysis
- Misconception detection
- Identification of missing concepts
- Personalized assessment question generation
- Difficulty-based question generation
- Requirement-based answer scoring
- Partial-credit evaluation
- Automated understanding classification
- Strength and weakness identification
- Personalized learning roadmap
- Practical exercises and completion criteria
- Downloadable JSON assessment reports
- Interactive Streamlit interface
- Session state management and assessment reset

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| LangChain | LLM application development |
| Groq | LLM inference |
| GPT-OSS-120B | Language model |
| LCEL | Chain composition |
| ChatPromptTemplate | Structured prompt engineering |
| JsonOutputParser | Structured output parsing |
| Streamlit | Interactive web application |
| Python-dotenv | Environment variable management |
| JSON | Report generation |

## System Architecture

```mermaid
flowchart TD
    A[Student Input] --> B[Initial Knowledge Analysis]
    B --> C[Misconception and Knowledge Gap Detection]
    C --> D[Personalized Question Generation]
    D --> E[Student Answers]
    E --> F[Requirement-Based Answer Evaluation]
    F --> G[Score Calculation]
    G --> H[Knowledge Profile]
    H --> I[Personalized Learning Roadmap]
    I --> J[Downloadable JSON Report]
```

## How It Works

### 1. Student Input

The student provides:

- Topic
- Knowledge level
- Explanation of the topic

### 2. Initial Knowledge Analysis

The LLM analyzes the explanation to identify:

- Correct concepts
- Misconceptions
- Concepts not yet demonstrated
- Areas for improvement

### 3. Personalized Assessment

The system generates five targeted questions covering:

1. Basic conceptual understanding
2. Misconception verification
3. Missing concepts
4. Practical application
5. Scenario-based reasoning

### 4. Answer Evaluation

Each answer is evaluated using requirement-based scoring.

The system:

- Identifies essential question requirements.
- Distributes marks across requirements.
- Evaluates each requirement independently.
- Awards partial credit.
- Identifies correct points and misconceptions.
- Provides suggested correct answers and feedback.

### 5. Knowledge Profile

Concepts are classified using individual question scores.

| Score | Classification |
|---|---|
| 8–10 | Strength |
| 5–7 | Needs improvement |
| 0–4 | Weakness |

### 6. Personalized Learning Roadmap

The application generates a roadmap containing:

- Prioritized learning concepts
- Learning objectives
- Recommended activities
- Practical exercises
- Completion criteria
- Final recommendations

### 7. Report Generation

The complete assessment can be downloaded as a structured JSON report.

## Understanding Score

The overall understanding score is calculated as:

Understanding Score (%) = (Total Score / Maximum Score) × 100

| Percentage | Understanding Level |
|---|---|
| 90–100% | Excellent understanding |
| 70–<90% | Good understanding |
| 50–<70% | Partially correct understanding |
| 30–<50% | Limited understanding |
| >0–<30% | Very limited understanding |
| 0% | No correct understanding demonstrated |

## Model Evaluation

The evaluation pipeline was tested using development and held-out test cases covering Python, Machine Learning, Deep Learning, SQL, NLP, Statistics, and Generative AI.

### Evaluation Results

| Metric | Development Tests | Held-out Tests |
|---|---:|---:|
| Test cases | 6 | 6 |
| Mean Absolute Error | 0.17 | 0.00 |
| Root Mean Squared Error | 0.41 | 0.00 |
| Exact Score Agreement | 83.33% | 100% |
| Within-One-Mark Agreement | 100% | 100% |

### Prompt Optimization Results

| Metric | Initial Prompt | Optimized Prompt |
|---|---:|---:|
| MAE | 0.83 | 0.17 |
| RMSE | 1.22 | 0.41 |
| Exact Agreement | 50% | 83.33% |
| Within-One-Mark Agreement | 66.67% | 100% |

The requirement-based scoring prompt improved agreement with reference scores on the development test cases.

These results are preliminary and based on a small, manually constructed test set with provisional reference scores. They do not establish general scoring accuracy or independent expert validation.

## Sample Assessment

Topic: Overfitting in Machine Learning

Knowledge Level: Intermediate

| Question | Score |
|---|---:|
| Overfitting and generalization | 10/10 |
| Training duration and overfitting | 0/10 |
| Validation and early stopping | 5/10 |
| Regularization techniques | 7/10 |
| Diagnostic and corrective actions | 10/10 |
| Total | 32/50 |

Understanding Score: 64%

Understanding Level: Partially correct understanding

The system successfully generated a personalized roadmap targeting the identified knowledge gaps.

## Project Structure

```text
KnowledgeGap_AI/
│
├── app.py
├── knowledgegap.ipynb
├── evaluation_report.json
├── requirements.txt
├── README.md
├── .gitignore
└── .streamlit/
    └── config.toml
```

## Installation and Setup

### 1. Create a Virtual Environment

```bash
python -m venv venv
```

### 2. Activate the Environment

macOS/Linux:

```bash
source venv/bin/activate
```

Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the API Key

Create a `.env` file in the project directory.

```env
GROQ_API_KEY=your_groq_api_key
```

Never upload your API key to GitHub.

### 5. Run the Application

```bash
streamlit run app.py
```

## Limitations

- LLM-generated feedback may contain technical inaccuracies.
- Scores may vary between model responses.
- Evaluation was performed on a limited number of test cases.
- Reference scores have not been independently validated by subject experts.
- The application requires internet access and a valid Groq API key.
- Student inputs are processed by an external LLM provider.
- The application provides formative learning feedback, not certified academic assessment.

## Future Enhancements

- Larger evaluation datasets
- Expert-validated reference answers
- Adaptive assessment difficulty
- Multi-topic assessment
- Student progress tracking
- Reassessment after roadmap completion
- Multilingual support

## Conclusion

KnowledgeGap AI demonstrates how Large Language Models, LangChain, structured prompt engineering, and requirement-based evaluation can be combined to create a personalized educational assessment system without model training or a vector database.
