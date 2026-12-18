# CrewAI automatic lead scheduler

A prototype that turns an inbound lead email into a draft reply: it reads the lead, picks matching properties from a Coda inventory table, and adds a Google Calendar booking link for a tour. It is built with [CrewAI](https://github.com/crewAIInc/crewAI) and LangChain, and was written for an office-space leasing workflow (property inventory in Coda, tours booked through a Google Calendar appointment schedule).

> **Status: working prototype, not a running service.** Gmail is a local sample file, the output is a draft that is logged and never sent, and the pinned dependencies no longer install. See [Status and known limitations](#status-and-known-limitations) before relying on it.

## How it works

Three agents run in sequence. Each task receives the previous task's output as context.

```
gmail.json  (sample lead emails)
   |
   v
Lead Intake Specialist      tool: read_gmail
   -> JSON: lead_name, main_request, desired_property_details
   |
   v
Property Knowledge Specialist   tool: read_coda_inventory  (Coda API)
   -> up to two matching properties (address, size, price, available_date)
   |
   v
Scheduling Coordinator      tool: provide_booking_link
   -> draft reply email: acknowledges the inquiry, lists the properties,
      hyperlinks "booking link" to the Google Calendar appointment page
```

The result of `crew.kickoff()` is logged as `=== FINAL OUTPUT ===`. Nothing is emailed.

The language model is OpenAI `gpt-4o-mini` (temperature 0, `max_tokens` 512), configured in `config/llm.py`. Every agent also gets the same short rule set (`BASE_INSTRUCTIONS`): use the tools, do not invent information, say what is missing.

## Project layout

| Path | Role |
|---|---|
| `crew_script.py` | Entry point. Builds the crew from the three agents and three tasks and runs it. |
| `agents/lead_intake.py`, `knowledge_base.py`, `schedule.py` | The three agents used by the crew. |
| `tasks/lead_reply_task.py` | The three tasks: intake, property lookup, scheduling and reply. |
| `tools/gmail_tool.py` | `read_gmail`: reads sample leads from `gmail.json` and filters by a query string. |
| `tools/coda_tool.py` | `read_coda_inventory`: fetches rows and columns for the Available and Unavailable Inventory tables from the Coda API. |
| `tools/google_calendar_tool.py` | `provide_booking_link` (used) and `read_google_calendar` (not attached to any agent). |
| `config/llm.py` | OpenAI client, model settings and the shared agent rules. |
| `gmail.json` | Two sample lead emails (`from`, `subject`, `body`). |
| `coda.py` | Standalone script that caches one Coda table to `coda.json`. Not used by the crew. |
| `cred_init.py` | One-off Google OAuth flow that writes `token.json`. Only needed by `read_google_calendar`. |

## Configuration

Create a `.env` file in the repository root:

```
OPENAI_API_KEY=...
CODA_API_KEY=...
```

Also edit these hard-coded values for your own setup:

- `agents/schedule.py`: the email signature (name, title, phone) in the scheduling agent's backstory.
- `tools/google_calendar_tool.py`: the Google Calendar appointment schedule ID and booking link.
- `tools/coda_tool.py`: the Coda doc, page and table IDs (`DOC_ID`, `PAGE_ID`, `INVENTORY_TABLES`).

Credential files (`.env`, `credentials.json`, `client_secret.json`, `token.json`, `token.pickle`) are listed in `.gitignore`.

## Run

From the repository root (the modules import `agents`, `tasks` and `tools` as top-level packages):

```bash
python crew_script.py
```

Python 3.10 to 3.12 is the range the pinned CrewAI version supports. This command has not been run end to end in the current setup; see the next section.

### Google Calendar authorization (optional)

The current crew only returns a fixed booking link and needs no Google credentials. To use the calendar-reading tool, download an OAuth client file as `credentials.json`, then run `python cred_init.py` once. It opens a browser and writes `token.json` with read-only calendar scopes.

## Status and known limitations

Checked by reading all of the code and attempting a fresh install on 2026-12-18. The crew itself was not run, because that needs live OpenAI and Coda keys.

**Does not install as pinned.** `pip install -r requirements.txt` fails to resolve with a current resolver: `crewai-tools==0.3.0` requires `lancedb>=0.5.4,<0.6.0`, and no matching `lancedb` was available (tried Python 3.10, 3.11 and 3.12). Loosening `crewai-tools` instead resolved to a very old release that has no `tool` decorator and breaks every `from crewai_tools import tool`. A working install needs either an environment frozen from when the project last ran (September 2025) or a port to a current CrewAI, which keeps the `@tool` decorator under `crewai.tools`. I did not verify a port. `config/llm.py` also imports `langchain_openai`, and `tools/coda_tool.py` imports `requests`; neither is listed in `requirements.txt`.

**Mocked and fixed inputs**
- Lead emails come from `gmail.json`. There is no Gmail API code.
- The booking link is a constant; no calendar call is made to produce it.
- Coda IDs are hard-coded. `coda.py` uses `dXjVBxN9zV_` as the doc ID and `tools/coda_tool.py` uses `XjVBxN9zV_` (without the leading `d`); the crew uses the second.
- The intake and property tasks describe the data as coming from Gmail and `coda.json`; in practice the property agent calls the Coda API through its tool, and the crew does not read `coda.json`.

**Output is a draft only.** There is no send step, and no step that records the lead or the chosen properties.

**Unused code**
- `agents/scheduling_coordinator.py`, `tasks/calendar_task.py` and `tools/calendar_tool.py` are not part of the crew. `read_calendar_slots` reads a `calendar.json` that is not in the repo, and `tools/calendar_tool.py` repeats a second copy of `read_gmail`.
- `read_google_calendar` is not attached to any agent. It assumes Friday 9:00 to 17:00 one-hour slots and filters them against the primary calendar's busy times; it does not read the appointment schedule itself.
- `config/llm.py` imports `ChatOllama` and `requirements.txt` includes `ollama`, but only OpenAI is used.
- `crew_script.py` imports `Process` but does not set it, so the crew relies on CrewAI's default process.

**Other**
- The tools print debug lines to stdout.
- The agents are told what the model should do in prose; nothing checks that the final email contains the booking link or the properties.

## Possible next steps

- Replace `gmail.json` with a real Gmail read (and mark processed leads).
- Add a human-approval step before any email is sent.
- Fix and freeze the dependencies, or port to a current CrewAI.
- Move the signature, IDs and booking link out of the code into configuration.
