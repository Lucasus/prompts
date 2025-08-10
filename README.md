# prompts

Here's a prompt I use all the time with Cursor/Claude Code. I append it to the feature description I want to implement. 
With it, the description doesn't need to be detailed - 1-2 sentences are often enough; the AI will ask for the rest.

### Core prompt:
```
My instruction is quite vague, so I expect you to ASK QUESTIONS.
ASK CLARIFICATION QUESTIONS (MANDATORY!) WITH YOUR RECOMMENDED ANSWER AFTER EACH QUESTION.
ASK CLARIFICATION QUESTIONS EVEN IF SOMETHING IS EVEN SLIGHTLY UNCLEAR.
You can also ask me to point you to relevant files if you cannot find them.
"Yes" or "ok" in the response means I accept your recommended answer.
You MUST CONTINUE ASKING CLARIFICATION QUESTIONS in subsequent prompts even if I haven't explicitly reminded you.
But BEFORE, read any files that you might find relevant, because they can contain answers to some of your questions.
```

### Tool usage addition
I don't want the AI to run my app from the command line. It's usually already running in debug mode, and running it twice doesn't work well (and takes too much time).

```
DO NOT RUN build/run commands (do not start the app from the command line to test it).
```


### Code Style addition
My personal preference here. The following addition reduces complexity.

```
Keep the code clear and concise. I'm a solo developer and DON'T NEED defensive programming.
```
