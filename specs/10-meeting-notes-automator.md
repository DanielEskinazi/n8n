# Meeting Notes Automator

## Overview
Automatically processes meeting recordings, generates transcripts and AI-powered summaries, extracts action items, creates tasks in a project management tool, and emails the summary to attendees.

## Trigger
- **Type:** Webhook (POST)
- **Source:** Zoom recording webhook, Google Meet via Google Drive trigger, or manual upload webhook
- **Payload:** Recording URL or file reference, meeting title, attendees list

## Workflow Steps
1. **Trigger** — receive notification that a recording is ready
2. **Download recording** — fetch audio/video file from Zoom API or Google Drive
3. **Transcribe** — send audio to a transcription service:
   - Option A: OpenAI Whisper API
   - Option B: AssemblyAI API (supports speaker diarization)
   - Option C: Deepgram API
4. **AI Summarize** — send transcript to LLM with structured prompt:
   - **Summary:** 3-5 sentence overview of the meeting
   - **Key Decisions:** bulleted list of decisions made
   - **Action Items:** structured list with: task description, assignee, due date (if mentioned)
   - **Open Questions:** unresolved topics that need follow-up
   - **Parking Lot:** topics that were deferred
5. **Create tasks** — for each action item:
   - Create task in Asana/Linear/Jira/Todoist
   - Assign to the right person
   - Set due date if extracted
   - Link back to the meeting notes
6. **Store notes** — save the full summary to Notion/Google Docs:
   - Page title: `{meeting title} — {date}`
   - Sections: Summary, Decisions, Action Items, Open Questions, Full Transcript (collapsed)
7. **Email attendees** — send a formatted summary email to all participants
8. **Clean up** — delete the downloaded recording file (if stored temporarily)

## Output Format (email/Notion)
```
# Team Standup — March 19, 2026

## Summary
The team discussed the Q2 roadmap priorities, reviewed the auth migration timeline,
and addressed the staging environment instability.

## Key Decisions
- Auth migration will ship in two phases (v1 by April 1, v2 by April 15)
- Staging environment will be rebuilt from scratch this week

## Action Items
- [ ] @alice: Draft auth migration plan by March 22
- [ ] @bob: File infra ticket for staging rebuild by March 20
- [ ] @carol: Update Q2 roadmap doc with revised timeline by March 21

## Open Questions
- Should we support SSO in the first auth phase?
- Budget approval needed for additional staging resources
```

## Credentials Required
- Zoom OAuth2 or Google Drive OAuth2
- OpenAI API key (Whisper + chat) or AssemblyAI/Deepgram key
- Asana/Linear/Jira API token
- Notion API key or Google Docs OAuth2
- Gmail OAuth2

## Error Handling
- If transcription fails, notify the meeting organizer and save recording link for manual processing
- If attendee name → task assignee mapping fails, create unassigned tasks and flag
- If recording is too long (>2h), split into chunks for transcription
- `continueOnFail` on task creation (don't let one failed task block the rest)

## Configuration Options
- Transcription provider (Whisper, AssemblyAI, Deepgram)
- Task management tool
- Notes storage (Notion, Google Docs, Confluence)
- Attendee name → tool username mapping
- Meeting types to process (skip casual 1:1s, only process team meetings)
- Auto-delete recordings after processing (yes/no)
- Language (for transcription)
