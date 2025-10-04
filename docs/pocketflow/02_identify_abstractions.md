# Chapter 2: Identify Abstractions

Coming from [Fetch Repo](01_fetch_repo.md), we now have a tidy snapshot of the project files. Our next friendly task is to spot the big ideas hidden in that pile so a newcomer doesn’t feel like they’re wandering a giant library without signs.

## Why "Identify Abstractions" matters
Imagine Jess, a new teammate, wants to understand PocketFlow Tutor in an afternoon. Instead of browsing every file, Jess just needs the headline concepts—"UI Builder", "Lesson Planner", "Storage Helpers"—and the places they live. The Identify Abstractions stage does exactly that: it scans the freshly fetched repo summary, asks a large language model (LLM) for help, and returns a short list of must-learn concepts mapped to their files.

Think of it like color-coding sticky notes on a textbook. The notes don’t replace the chapters, but they guide you straight to the important pages.

## A simple use case
Let’s recreate Jess’s journey. We feed the normalized repo info into the abstraction finder, then show the user-friendly results.

```python
from pipeline.identify_abstractions import exec

concepts = exec(repo_summary)
print(concepts.primary)
```
After importing the helper, we run `exec` with the cleaned repository summary. The returned object includes a `primary` list containing the beginner must-knows you can show in the tutor UI.

### What does the output look like?
The function usually returns a dictionary similar to:

```python
{
  "primary": ["Fetch Engine", "Lesson Renderer"],
  "files": {"Fetch Engine": ["/engine/fetch.py"]}
}
```
Here we see two highlighted ideas plus the files that illustrate them. You could render this in a sidebar or use it to organize future explanations.

## Key pieces to grasp
1. **Prompt creation** – We craft a friendly instruction for the LLM so it knows we want beginner-facing abstractions.
2. **LLM response** – The model writes a YAML list describing the concepts and related files.
3. **Normalization** – We reshape the YAML into predictable Python structures so later chapters can reuse it without surprises.

## Step-by-step flow
Let’s zoom in with a quick diagram showing the conversation between the components:

```mermaid
sequenceDiagram
    participant U as Tutor UI
    participant IA as Identify Abstractions
    participant LLM as Language Model
    participant N as Normalizer
    participant R as Repo Summary
    U->>IA: Provide repo summary
    IA->>LLM: Ask for beginner abstractions
    LLM-->>IA: Return YAML description
    IA->>N: Clean and shape the data
    N-->>U: Ready-to-display concepts
```
The UI hands the repo summary to Identify Abstractions, which chats with the LLM. A normalizer tidies the response before the UI reads it.

## Under the hood
Here’s the heart of the implementation inside `pipeline/identify_abstractions.py`:

```python
def exec(...):
    response = call_llm(prompt)
    data = yaml.safe_load(response)
    return normalize(data)
```
`exec` builds the prompt (not shown here), calls the LLM, parses the YAML using `yaml.safe_load`, and finally `normalize` gives us consistent keys like `primary`, `secondary`, and `files`.

### Walking through the internals
1. **Prepare prompt** – The function includes a template that reminds the LLM to think like a beginner teacher and to keep the YAML short.
2. **Call the LLM** – `call_llm` sends that prompt along with the repo summary to whichever model you configured (e.g., GPT-4). If the response is empty, the function can retry or log a warning.
3. **Parse YAML safely** – We use `yaml.safe_load` so arbitrary Python objects aren’t executed.
4. **Normalize fields** – `normalize` fills in defaults, ensuring later stages always receive lists and strings in the expected shape.

### Extending the behavior
Want to add more nuance? You can wrap the output in additional metadata. For example, you might tag each abstraction with a confidence score coming from the LLM.

```python
for concept in concepts["primary"]:
    concept["confidence"] = 0.9
```
You could run this immediately after `exec` to enrich the display without touching the core pipeline.

## Wrapping up
By the end of this chapter you learned how Identify Abstractions acts as a friendly librarian: it reads the repo summary, asks the LLM for digestible concepts, and returns an organized list that welcomes newcomers. In the next chapter we will see how those concepts connect to each other in [Analyze Relationships](03_analyze_relationships.md), turning sticky notes into a helpful mind map.
