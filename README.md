# Resume Candidate Screening System

## Project Overview

This project develops a machine learning-based resume screening system that helps recruiters compare candidates against a job description.

The system automatically:

- Cleans resume text
- Extracts relevant skills
- Extracts required skills from a job description
- Calculates skill-match scores
- Calculates resume-to-job text similarity
- Ranks candidates
- Identifies missing skills and skill gaps

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- TF-IDF
- Cosine Similarity

## Workflow

1. Load resume dataset
2. Clean resume text
3. Extract candidate skills
4. Define a target job description
5. Extract required job skills
6. Compare candidate skills with job requirements
7. Calculate text similarity using TF-IDF and cosine similarity
8. Calculate final candidate scores
9. Rank candidates
10. Identify skill gaps

## Candidate Scoring

The final candidate score combines:

- 70% Skill Match
- 30% Text Similarity

This gives greater importance to actual required skills while also considering overall resume similarity to the job description.

## Output

The system generates:

- Candidate ranking
- Skill match percentage
- Text similarity percentage
- Final candidate score
- Matched skills
- Missing skills

## Project Files

- `Resume_Candidate_Screening.ipynb` — complete project notebook
- `candidate_ranking.csv` — ranked candidate results
- `candidate_ranking.png` — top candidate visualization
- `requirements.txt` — Python dependencies

## Business Applications

This system can help recruiters:

- Reduce manual resume screening
- Quickly identify relevant candidates
- Compare candidates against job requirements
- Identify missing skills
- Prioritize candidates for further review

## Future Improvements

- Use transformer-based NLP models
- Add multiple job descriptions
- Extract skills using Named Entity Recognition
- Add experience and education scoring
- Build a Streamlit web application
- Support PDF and DOCX resume uploads
- Add recruiter feedback and model refinement

## Author

**Dinesh Pothina**
