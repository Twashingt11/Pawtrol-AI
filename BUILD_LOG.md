
# BUILD_LOG.md — Pawtrol AI
Note: Extended on the action application post it being made. Some features, or tools
may not be included.

Task 1 — Scaffold repo + CLAUDE.md
- Brief: Set up the GitHub repo and write CLAUDE.md
- What Claude proposed:
- What I changed before approving:
- Verification:
- One thing I learned:

Task 2 — Get camera working
- Brief: Use OpenCV to pull live frames from webcam or video file
- What Claude proposed:
- What I changed before approving:
- Verification:
- One thing I learned:

Task 3 — Detect animals in the frame
- Brief: Plug in YOLOv8 to draw bounding boxes around animals
- What Claude proposed:
- What I changed before approving:
- Verification:
- One thing I learned:

Task 4 — Figure out what the animal is doing
- Brief: Label behavior state from movement patterns
- What Claude proposed:
- What I changed before approving:
- Verification:
- One thing I learned:

 Task 5 — Save behavior events to a database
- Brief: Log timestamped events to SQLite
- What Claude proposed:
- What I changed before approving:
- Verification:
- One thing I learned:

Task 6 — Send an alert when something weird happens
- Brief: Fire a notification on unusual behavior
- What Claude proposed:
- What I changed before approving:
- Verification:
- One thing I learned:

Task 7 — Generate a daily summary with AI
- Brief: Send event log to Claude API, get plain-English summary back
- What Claude proposed:
- What I changed before approving:
- Verification:
- One thing I learned:

Task 8 — Write tests
- Brief: Test behavior detector and event logger
- What Claude proposed:
- What I changed before approving:
- Verification: pytest passes
- One thing I learned:

Task 9 — Write the README
- Brief: Install and usage instructions
- What Claude proposed:
- What I changed before approving:
- Verification: followed own instructions on fresh setup
- One thing I learned:

 Task 10 — Full end-to-end run
- Brief: Run whole pipeline on test video, try bad inputs
- What Claude proposed:
- What I changed before approving:
- Verification:
- One thing I learned:

 Task 11 — Tag v0.1
- Brief: Mark finished version with git tag
- What Claude proposed: n/a
- What I changed before approving: n/a
- Verification: tag visible on GitHub releases page
- One thing I learned:

#AI Workflow
Planning lane: Used Claude (web chat) to scope the feature list, 
push back on over-engineering, and decompose tasks into the right order. 
Web chat was better here than Claude Code because I wasn't touching files 
yet, just thinking out loud.

Executing lane: Claude Code handled the heavy lifting, writing the 
YOLOv8 integration, the SQLite logger, and the alert logic. I stayed in 
plan mode until I understood what it was about to do, then approved.

Polishing lane: Came back to web chat to clean up the README and 
tighten the LLM prompt for the daily summary. Easier to iterate on prose 
here than in a terminal.

Reviewing lane: I reviewed every diff myself before approving. Claude 
Code caught a missing null check in the event logger that I would have 
missed.

One moment Claude Code outperformed web chat: When I needed to wire 
up OpenCV with YOLOv8, Claude Code could see the actual file structure 
and imports, web chat would have been guessing.

One moment I switched mid-task: Started asking Claude Code to write 
the daily summary prompt, realized it kept making it too verbose. Switched 
to web chat to iterate on the prompt wording faster, then pasted the 
final version back.





Where did the agentic workflow let me ship more than I could alone?

The YOLOv8 integration would have taken me a full day by myself. I'd never used a computer vision library before, and just figuring out the right imports, model loading, and frame preprocessing would have eaten most of my 4 hours before I wrote a single line of actual project logic. Claude Code got that scaffolding done in maybe 20 minutes. That freed me to focus on the parts that actually required my judgment what counts as "pacing," how to structure the event log, what the alert threshold should be. The agentic workflow basically compressed the "figure out the library" phase so I could spend time on the "figure out the product" phase.

Where did I have to step in and override Claude?

The daily summary prompt was the clearest example. Claude kept writing summaries that were way too long and formal like a medical report. I knew from thinking about who would actually use this (a pet owner checking their phone) that the summary needed to be short, casual, and scannable. Claude didn't know that because I hadn't told it. Once I gave it a concrete example of the tone I wanted, it got there. The lesson: Claude can write the thing, but I have to know what the thing is supposed to feel like to a real user.

What did this project reveal about my judgment and my gaps?

This is the one I've been thinking about most.
The gap I didn't expect: I don't actually know how to scope a project yet. When I wrote the task list, I listed "behavioral pattern learning via machine learning" as one task. One task. In reality that's probably a two week project on its own. I didn't know enough about ML to realize I was treating a massive problem like a checkbox. Claude didn't push back on that it just started proposing approaches and I had to figure out mid build that I needed to simplify it down to basic heuristics instead of actual ML. That was humbling. The judgment I'm actually proud of: I caught when Claude was over engineering things. It wanted to add a full REST API and a React dashboard in the first pass. I knew that was scope creep and cut it. That felt like a real decision, not just approving whatever it suggested.
The gap I still have: I don't fully understand what's happening inside the detection model. I can use YOLOv8 but I couldn't explain why it works or debug it if it started failing in a weird way. That's a real gap. I need to actually learn the fundamentals of computer vision, not just how to call the library.

How will I bring this into my internship?

On day one, before I write any code, I'm going to ask what the team's conventions are and write them into a CLAUDE.md equivalent even if the team doesn't use Claude. The act of writing down "here's what we don't do" forces me to actually learn the codebase norms instead of guessing.
The bigger thing I'm bringing: I now know that AI is fast at execution and bad at knowing what you actually want. My job at an internship isn't to type code it's to have enough judgment to know what the right thing to build is. The workflow taught me that the thinking has to be mine. The typing can be Claude's.
