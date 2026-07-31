AI Resume Parser & Candidate Ranking System

An intelligent resume-screening application that extracts structured candidate information from PDF and DOCX resumes, compares it with a job description, calculates a relevance score, and ranks applicants using Groq-hosted large language models.

Overview

Manual resume screening can be repetitive and time-consuming. This project automates the initial evaluation process by:

Converting job descriptions into structured hiring requirements

Extracting candidate details from resumes

Comparing candidate profiles with role requirements

Identifying matching and missing skills

Calculating an overall match percentage

Ranking the strongest and weakest candidates

The current example evaluates candidates against an Amazon SDE-I job description, but the job description can be replaced with any role.

Features

AI-powered job-description analysis

Semantic resume parsing instead of heading-only extraction

PDF and DOCX resume support

Structured and validated output using Pydantic

Skill-gap identification

Experience and education matching

Candidate scoring from 0 to 100

Automatic candidate ranking

Environment-based API-key management

Configurable job description and AI model

How It Works

flowchart TD
    A[Job description] --> B[Extract role requirements]
    C[PDF and DOCX resumes] --> D[Extract resume text]
    D --> E[Parse candidate profile]
    B --> F[AI-based comparison]
    E --> F
    F --> G[Match score and details]
    G --> H[Rank candidates]
    H --> I[Display top and lowest candidates]

For every supported resume, the application makes two AI requests:

Parse the resume into a structured candidate profile.

Compare that profile with the structured job requirements.

Technology Stack

Python 3.10+

Groq API

GPT-OSS 120B

Pydantic

PyPDF

python-docx

python-dotenv

Project Structure

ai-resume-parser/
├── main.py
├── .env
├── .gitignore
├── requirements.txt
├── README.md
└── resumes/
    ├── candidate-one.pdf
    ├── candidate-two.docx
    └── candidate-three.pdf

Installation

1. Clone the repository

git clone https://github.com/your-username/ai-resume-parser.git
cd ai-resume-parser

Replace the sample URL with your actual GitHub repository URL.

2. Create a virtual environment

Windows:

python -m venv venv
venv\Scripts\activate

macOS/Linux:

python3 -m venv venv
source venv/bin/activate

3. Install the dependencies

python -m pip install --upgrade pip
pip install groq python-dotenv pydantic pypdf python-docx

Alternatively, create a requirements.txt file containing:

groq
python-dotenv
pydantic>=2.0
pypdf
python-docx

Then install everything with:

pip install -r requirements.txt

Configuration

Create a .env file in the project root:

GROQ_API_KEY=your_groq_api_key

Generate an API key from the Groq Console.

[!IMPORTANT]Never commit your .env file or expose your API key publicly.

Add the following entries to .gitignore:

.env
venv/
__pycache__/
*.pyc

Usage

Add candidate resumes to the resumes directory.

Open main.py.

Replace the value of job_description with the required vacancy.

Run the application:

python main.py

The program processes every PDF or DOCX resume in the folder and prints results similar to:

Processing: candidate-one.pdf
Score: 84.5

Processing: candidate-two.docx
Score: 72.0

TOP 2 CANDIDATES
Candidate One - 84.5 %
Candidate Two - 72.0 %

LOWEST 2 CANDIDATES
Candidate Three - 58.0 %
Candidate Four - 46.5 %

Extracted Resume Fields

The parser extracts:

Name

Email address

Phone number

Total experience

Technical and professional skills

Employment and internship experience

Education

Projects

Certifications

Job-Matching Criteria

Candidates are evaluated using:

Required skill alignment

Preferred skill alignment

Education requirements

Minimum experience

Relevant projects and internships

Responsibilities associated with the role

Missing important skills

Overall profile relevance

Supported File Types

Format

Supported

Notes

PDF

Yes

Works best with text-based PDFs

DOCX

Yes

Reads paragraphs and tables

DOC

No

Convert the file to DOCX first

Scanned PDF

Limited

OCR is not currently implemented

Current Limitations

Scanned or image-only PDFs may not contain extractable text.

AI-generated scores may vary slightly between executions.

The application currently runs through the command line.

The job description is stored directly in the Python file.

Results are printed but are not yet saved to a database or report.

Processing a large number of resumes may be affected by API rate limits.

Recommended Future Enhancements

Streamlit or React-based dashboard

Resume upload interface

Editable job-description form

OCR support for scanned resumes

CSV/Excel result export

Database integration

Detailed candidate reports

Configurable scoring weights

Duplicate-resume detection

Batch-processing progress indicator

Authentication and role-based access

Responsible Use

This application should assist recruiters rather than make final hiring decisions. AI-generated results can contain inaccuracies or reflect bias. Candidate scores should always be reviewed by a qualified person, and sensitive resume data should be handled according to applicable privacy and employment regulations.

Contributing

Contributions are welcome. To contribute:

Fork the repository.

Create a feature branch.

Commit your changes.

Push the branch.

Open a pull request.

License

This project is intended for educational and portfolio use. Add an appropriate open-source license, such as the MIT License, before distributing or accepting external contributions.

Author

Raghav Bansal

B.Tech in Artificial Intelligence and Machine Learning

GitHub: Raghavbansal2424
