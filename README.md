# LinkedIn Post Generator (n8n + Tavily + Gemini)

This workflow automates creating and publishing LinkedIn posts.  
It’s designed to sound natural and casual, so the posts don’t look “AI-generated.”

---

## Features

- Collect a topic + target audience via a form
- Use **Tavily** to fetch fresh, real-time research
- Generate a LinkedIn post in **simple, human-like English** with **Google Gemini**
- Publish directly to your LinkedIn account

The workflow avoids AI-style jargon, formatting symbols, and unnatural vocabulary.  
It writes posts in a casual, story-like way.

---

## Setup

1. Import `workflow.json` into your n8n instance.
2. Add your own credentials:
   - **Tavily API Key** → [Get it here](https://tavily.com)
   - **Google Gemini API Key**
   - **LinkedIn OAuth2 API** → connect your LinkedIn account
3. Save and activate the workflow.

---

## How It Works

1. **Form Trigger** → User enters `Post Topic` + `Target Audience`.
2. **Tavily Tool** → Fetches latest info related to the topic.
3. **Research Agent (Gemini)** → Writes a casual LinkedIn post that feels human.
4. **LinkedIn Node** → Publishes the post automatically.

---

## Example

**Input:**  
Post Topic: The impact of AI in small businesses
Target Audience: Entrepreneurs and startup founders

**Output:**  
A short, casual LinkedIn post that tells a simple story, includes real insights (from Tavily), and ends with a light call-to-action.

---

## Customization

- To change the **writing style**, edit the system message in the `Research Agent` node.
- To switch from “casual storytelling” to “professional” or “educational,” adjust the tone instructions.
- You can add more form fields (like “tone” or “hashtags”) in the Form Trigger.
