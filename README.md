# Blog Generator with OpenAI 📝

A Python CLI app that generates blog paragraphs using GPT-3.5, built as part of the [Codedex](https://www.codedex.io) Python course.

## What it does

Enter a topic and GPT-3.5 will write a paragraph about it. You can keep generating paragraphs on different topics until you're done!

## Setup

1. **Clone the repo**
   ```bash
   git clone https://github.com/matsouka-maria/blog_generator.git
   cd blog_generator
   ```

2. **Create and activate a virtual environment** (optional but recommended)
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Create a `.env` file** in the root directory with your OpenAI API key:
   ```
   API_KEY=your_openai_api_key_here
   ```
   You can get an API key at [platform.openai.com](https://platform.openai.com)

5. **Run the app**
   ```bash
   python blog_generator.py
   ```

## Usage

```
Write a paragraph? Y for yes, anything else for no. Y
What should this paragraph talk about? Why Python is great
...generated paragraph...

Write a paragraph? Y for yes, anything else for no. N
```

## Tech stack

- Python 3
- [OpenAI API](https://platform.openai.com/docs) (gpt-3.5-turbo-instruct)
- [python-dotenv](https://pypi.org/project/python-dotenv/)
