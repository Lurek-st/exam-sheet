# Exam Sheet

[简体中文](README.md) · **English** · [Download ZIP](https://github.com/Lurek-st/exam-sheet/archive/refs/heads/main.zip) · [Download the sample PDF](https://raw.githubusercontent.com/Lurek-st/exam-sheet/main/examples/ee1002-sample.pdf)

When I put together my EE1002 midterm sheet, I had a question in mind. If the exam changed the problem, could I still use the sheet to write the first line of my answer? I turned the routine I used for that course and the ones that followed into a skill you can use with your own course folder and agent.

## What a finished page looks like

[![Page one of my EE1002 midterm sheet, with question cues, worked circuit examples and superposition calculations.](examples/ee1002-preview.png)](examples/ee1002-sample.pdf)

This is page one of the sheet I used for EE1002. Find the 30 Ω resistor on the right of the circuit in Example A, in the middle column. No current flows through it when you calculate the open-circuit voltage. One line later, when you calculate the equivalent resistance, the same resistor counts. I put that reminder between the diagram and the first calculation. Click the page to download the PDF at print size, or give it to your agent as a layout reference.

## Start with whatever you know about the course

Download the ZIP above, unzip it, open Codex in that folder and invoke `$exam-sheet`. To use it from your own course project, copy the entire `.agents/skills/exam-sheet/` directory into that project's `.agents/skills/` folder. With another file-aware agent, point it to [SKILL.md](.agents/skills/exam-sheet/SKILL.md) and the linked [seven-step workflow](.agents/skills/exam-sheet/references/seven-steps.md). The sample page comes in the same download.

Use your first message to tell it what you'd tell a classmate. Type it or dictate it. Mention what the instructor said about the exam, how much paper you can take in, and the part of a question where you usually get stuck. Slides, tutorials, lab handouts, homework solutions, lecture transcripts and scans of your notes can all help. If they're already in a folder, give the agent the path.

Here's a first message you can adapt.

```text
$exam-sheet, start with step 1.
I'm studying for my [course name] final. My slides, tutorials and lecture transcripts are in [folder path].
Our instructor said [what you know about the exam rules]. I can usually do the calculation once I spot which worked example the question resembles.
Could you keep the original English questions and point out the words that tell me which method to use?
First, read the files and tell me what the exam covers and which materials look useful. Wait for me before moving on.
```

## A real exchange in Codex

When I started my MNE3046 sheet, I gave Codex the course name and the location of my slides and notes. I left out whether I could print on both sides. Here's an excerpt, translated from Chinese.

> **Me**　“You can read the relevant materials in our local workspace … Start with this local Markdown file. Step one.”
>
> **Codex**　The assessment guide says “one sheet of A4 paper/note allowed.” “I haven't found an explicit statement for this course about writing on both sides or printing.”
>
> **Me, in the next message**　“Both sides are allowed, and it can be printed … go on to step two.”

That was all I needed to add. Stay in the same chat, wait for the agent to finish, then send `Go to step 3`. If the instructor has clarified something since the last message, add it before that line.

| What to send | What happens |
| --- | --- |
| Go to step 2 | Recheck the scope and sheet rules against the course materials. |
| Go to step 3 | Look at actual problems. Which ones can you recognise from a diagram? Which turn on a few words in the question? |
| Go to step 4 | Try a different course problem and see whether those cues still work. |
| Go to step 5 | Pick the examples, individual questions and solution steps, and work out how much space they need. |
| Go to step 6 | Walk through a variation. Put any missing table heading, calculation or final explanation back into the plan. |
| Go to step 7 | Lay out the sheet, check the answers and print layout, try a problem with the finished sheet, and save the file locally. |

You can talk to your agent in the language you use to study. Tell it which language you want for the notes and which one you'll write the exam in. For example, “Explain the method in French, keep the original English question, and give me the final answer in English.”

Want a quick trial? [Try the forecasting example](examples/forecast-check.md). Changing one metric in the question changes which method you should recommend.

The skill and project documentation use the [MIT License](LICENSE). The EE1002 sample retains the course references and figure attributions printed on the page.
