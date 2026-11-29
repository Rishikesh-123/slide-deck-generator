# Slide Deck Generator

Turn a topic and rough notes into a PowerPoint deck. Claude drafts a 5 to 7 slide outline with bullets and speaker notes, and python-pptx builds the `.pptx` file. Built with LangChain and Streamlit.

## How it works
1. You enter a presentation topic and paste your notes into the Streamlit page.
2. A LangChain prompt asks Claude for a JSON outline: a title, then each slide's title, bullets and talking points.
3. The app parses the JSON and shows a slide-by-slide preview.
4. python-pptx writes the deck, with the talking points saved in each slide's speaker notes.

## Run it
```bash
git clone https://github.com/Rishikesh-123/slide-deck-generator
cd slide-deck-generator
python3 -m venv venv && source venv/bin/activate
pip install streamlit langchain-anthropic langchain-core python-dotenv python-pptx
echo "ANTHROPIC_API_KEY=your_key_here" > .env
streamlit run app.py
```
`presentation.pptx` in this repo is a sample of the output.

## Limitations
- Uses the default PowerPoint template, so slides are plain and need styling.
- If the model returns malformed JSON, generation fails instead of retrying.
- No automated tests yet.

## Built with
Python, LangChain, Anthropic Claude API, python-pptx, Streamlit.
