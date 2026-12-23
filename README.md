# Prompt engineering tool: early prototype

The first prototype for my final-year project (BSc Computing, University of Greenwich): a tool that
helps people write better prompts for a language model.

**This is a prototype, not the finished project.** It was built to try out the page layout and one
call to the OpenAI API. The later version, built with Next.js, is in a private repository.

## What works and what doesn't

| Part | Status |
| --- | --- |
| `index.html` | Layout only. The effectiveness score is a random placeholder, not a real measurement |
| `page2.html` | A form for choosing a prompting style and asking for suggestions |
| `server.js` | A small Express API. `POST /api/analyze-prompt` sends the prompt to `gpt-3.5-turbo` and returns a suggested rewrite |

## Running it

The pages open directly in a browser. The API needs Node and an OpenAI key:

```bash
npm install express cors openai dotenv
echo "OPENAI_API_KEY=your-key" > .env
node server.js   # http://localhost:3000
```
