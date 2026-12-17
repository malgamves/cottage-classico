# Cottage Clásico ’26: the Hack Night kit

Everything for the Hack Night at Craven Cottage on Thursday 17 December 2026: the football data, the ClickHouse starter kit and the setup for each of the six challenges.

Cottage Clásico ’26 is an EA Sports FC27 Competition + Hack Night. The hack runs on Fulham Pier, and the FC 27 Showdown runs downstairs in the Orange Box.

- [The afternoon](#the-afternoon)
- [How it works](#how-it-works)
- [The ClickHouse kit](#the-clickhouse-kit)
- [The six challenges](#the-six-challenges)
- [Football data](#football-data)

## The afternoon

All times are London time.

| Time | What happens |
|---|---|
| 2:00pm | Doors and check-in |
| 2:20pm | Welcome, then one minute from each partner |
| 2:45pm | Hacking starts |
| 5:15pm | 30 minutes to go |
| 5:45pm | Pens down, and the judges come to your table |
| 6:30pm | Winners and prizes |
| 6:45pm | The draw for four hack-night places in the FC 27 Showdown |
| 7:00pm | Food, drinks and the Showdown, downstairs in the Orange Box |

## How it works

- **Build solo.** Everyone builds on their own, so there are no teams.
- **One table, one challenge.** At check-in you're seated at a challenge table. Swaps close at 2:45pm.
- **Submit by 5:45pm.** One link each, a repo or a live URL, through the form in your Luma email.
- **Judging.** From 5:45pm your challenge's judges come to every builder at the table. You get two minutes, so show it working and skip the slides.
- **Every challenge uses the same four questions.** Does it work? Is it matchday? Is the tech used well? Is it creative? The partner's wish breaks a tie.
- **Two more prizes, open to everyone.** Best traced agent (Langfuse) and best use of ClickHouse are judged at every table at the same time. Each prize is tickets to Tottenham v Fulham on Wednesday 6 January.

Every partner's sign-up, credits and docs are below. The one exception is Lovable's credit code, which Lovable asked us to share in the room only: it's on Lovable's slide and with Max at the Lovable table.

## The ClickHouse kit

ClickHouse and Langfuse are optional on every challenge, and each has its own award.

- **ClickHouse Cloud:** start free at [clickhou.se/london-hack](https://clickhou.se/london-hack) and stream your match data in.
- **Agent skills:** `npx skills add clickhouse/agent-skills` makes your coding assistant better at ClickHouse.
- **SQL Playground:** public datasets to prototype against at [sql.clickhouse.com](https://sql.clickhouse.com).
- **MCP server:** connect your agent to ClickHouse with [github.com/ClickHouse/mcp-clickhouse](https://github.com/ClickHouse/mcp-clickhouse).
- **Langfuse:** trace and evaluate every step your agent takes at [langfuse.com](https://langfuse.com). The best traced agent wins a prize.
- **LibreChat:** put a chat front end on your agent with [librechat.ai](https://librechat.ai).

### Query a CSV straight from the web

ClickHouse reads files over HTTP with the `url` table function, so you can look at a dataset before you load it:

```sql
-- This season's Premier League results from football-data.co.uk
SELECT Date, HomeTeam, AwayTeam, FTHG AS home_goals, FTAG AS away_goals
FROM url('https://www.football-data.co.uk/mmz4281/2627/E0.csv', 'CSVWithNames')
LIMIT 10;
```

## The six challenges

### 1. The Matchday Agent, set by AWS

A matchday means juggling travel, tickets, food and meeting points across ten tabs. Build an agent, with a companion front end, that gets a fan from their front door to their seat, and reroutes them when the day doesn't go to plan, like a cancelled train or a closed gate. The judges throw a disruption at it live during your demo, so make the recovery the star.

- **Build on:** Amazon Bedrock models deployed with Amazon Bedrock AgentCore, with Langfuse to trace and evaluate each step.
- **Prize:** a $600 Amazon gift card for the winner.
- **AWS's wish:** show us the agent recovering when the plan breaks mid-journey.

**Get the starter pack:** [aws/matchday-agent-skills-final.zip](aws/matchday-agent-skills-final.zip). It holds six agent skills that work in Claude Code and Kiro, plus the plumbing: a data layer, Langfuse tracing, the AgentCore entrypoint, a companion page and scripts. You build the planner and the agent, and 13 acceptance tests tell you how far you've got.

**Before you start**

- An AWS account. Credit codes are at the AWS table.
- Region `us-west-2` (Oregon), with Bedrock access to Claude Sonnet 5.5 (`global.anthropic.claude-sonnet-5-5`), the starter's default model. Set `MATCHDAY_MODEL_ID` to use another.
- Python 3.11 to 3.13 (tested on 3.13), ideally in a venv, and AWS CLI v2 signed in with `aws configure` or SSO.
- To deploy: Node 20.12+, `uv`, and the AgentCore CLI: `npm install -g @aws/agentcore@latest`. Check that `agentcore --version` is 1.6 or later.
- Skip `bedrock-agentcore-starter-toolkit`. It installs a second `agentcore` command that clashes with the CLI, so if you installed it this morning, run `pip uninstall bedrock-agentcore-starter-toolkit`.
- A free Langfuse Cloud account and API keys from [langfuse.com](https://langfuse.com), for tracing.
- Optional: Kiro.

**Quick start**

```bash
unzip matchday-agent-skills-final.zip
bash matchday-agent-skills/install.sh /path/to/your-repo    # copies the skills for Claude Code and Kiro
cd /path/to/your-repo
bash .claude/skills/matchday-hackathon-playbook/scripts/scaffold.sh .
pip install -r requirements.txt
python scripts/preflight.py                                  # AWS login, region, model, S3 Tables, Langfuse, CLI
MATCHDAY_MODEL=dev python -m pytest -q tests --ignore=tests/acceptance   # plumbing: 5 pass
python -m pytest -q tests/acceptance                                     # 13 fail: turn them green
```

Then tell your coding agent: "Use the matchday-hackathon-playbook skill. We're starting level 1."

**Deploy early, then once more**

Each deploy takes 6 to 7 minutes, so deploy the starter about 20 minutes in and redeploy once near the end. In between, iterate locally with `python scripts/demo.py`. Set `MATCHDAY_TABLE_BUCKET_ARN` and your Langfuse keys first; the `matchday-agentcore-deploy` skill has the details.

```bash
agentcore create --name MatchdayAgent --template agent-python-strands --skip-git   # don't name it Matchday
python scripts/wire_agentcore.py MatchdayAgent    # re-run after every change to matchday/
cd MatchdayAgent && agentcore deploy --region us-west-2
```

**Rehearse the curveball.** The companion page's Custom event form pushes a train, gate or food vendor disruption into your agent's live feed, locally or on AgentCore, and the replan skill's Judges' curveballs section shows how to rehearse each one.

**After the event**, clean up with `python scripts/teardown_aws.py --arn $MATCHDAY_TABLE_BUCKET_ARN --agentcore MatchdayAgent`. Never commit `agentcore/.env.local`, Langfuse keys or AWS credentials.

**Docs**

- [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/)
- [AgentCore CLI quickstart](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-get-started-cli.html)
- [Langfuse with Amazon Bedrock AgentCore](https://langfuse.com/integrations/frameworks/amazon-agentcore)

### 2. The Moment Machine, set by Modal

Match insight usually arrives after the moment has passed. Build live models on Modal that explain fatigue, injury risk and tactics as the game unfolds, as a simulator or a live feed.

- **Build on:** Modal, for live models on serverless GPUs.
- **Prize:** a PS5 for the winner, and $300 in Modal credits for every builder.
- **Modal's wish:** the best use of Modal's serverless GPUs and Sandboxes.
- **Setup:** claim your credits and get set up at [modal-com.notion.site/kickoff](https://modal-com.notion.site/kickoff). Then `pip install modal` and `modal setup`.
- **Docs:** [modal.com/docs](https://modal.com/docs)

### 3. Ask the Cottage, set by Anthropic

Build a Claude-powered match analyst that follows the game as it happens. It answers the hard questions from live match data, like “why did we lose the midfield?” or “who should come on next?”

- **Build on:** the Claude API and the Claude Agent SDK.
- **Prize:** $1,000 in Claude API credits for the winning team, and $200 in credits for every builder.
- **Anthropic's wish:** show your work and go beyond a chatbot, so fans can see the agent reason its way to an answer they can trust.
- **Setup:** a Claude Console account at [platform.claude.com](https://platform.claude.com).
- **Credits:** claim your $200 at [platform.claude.com/offers/7a128b03-ff28-450b-ae89-d2db0d445351](https://platform.claude.com/offers/7a128b03-ff28-450b-ae89-d2db0d445351). Claim them by the end of Friday 18 December; they last 90 days once claimed.
- **Docs:** [Get started with the Claude API](https://platform.claude.com/docs/en/get-started) and the [Claude Agent SDK quickstart](https://code.claude.com/docs/en/agent-sdk/quickstart)

### 4. The 12th Player, set by Lovable

Fans bring the noise, the chants, the kits and the banners, but that energy stays inside the ground. Build a creative studio in Lovable where fans design chants, kits and banners and share them beyond the ground.

- **Build on:** Lovable, with Lovable AI for images and text.
- **Prize:** 1,000 Lovable credits for the winning build, and 100 credits for every participant.
- **Setup:** sign up at [lovable.dev/signup](https://lovable.dev/signup). The code for your 100 credits is shared in the room only.
- **Docs:** [docs.lovable.dev/features/ai](https://docs.lovable.dev/features/ai)

### 5. Build a coach, set by Temporal

Player fatigue, injuries and tactics are hard to model and even harder to explain. Build a coaching companion that gives fans professional-level insight into the game, and make it durable with Temporal.

- **Build on:** Temporal.
- **Prize:** a $700 Amazon gift card, plus $150 in Temporal Cloud credits for the winner.
- **Temporal's wish:** make it durable!
- **Setup:** sign up for Temporal Cloud at [temporal.io/get-cloud](https://temporal.io/get-cloud), or install the [Temporal CLI](https://docs.temporal.io/cli) and run a local dev server with `temporal server start-dev`.
- **Docs:** [docs.temporal.io](https://docs.temporal.io)

### 6. Every Fan Welcome, set by Mistral

International, visually impaired, deaf and neurodivergent fans miss out on announcements, signage and commentary. Build something with Mistral's models that gets every fan the announcements, signage and commentary they're missing today.

- **Build on:** Mistral's models through the Mistral API.
- **Prize:** Sony XM5 headphones, a Raspberry Pi 5 with the AI HAT, and a NuPhy keyboard or an Anker Prime power bank, plus API credits.
- **Setup:** a Mistral account at [console.mistral.ai](https://console.mistral.ai).
- **Credits:** get 200 Mistral API credits at [mistral-fulham-codes.mistraldemo.workers.dev](https://mistral-fulham-codes.mistraldemo.workers.dev/). The code goes to your Mistral email; redeem it at [admin.mistral.ai](https://admin.mistral.ai), then create an API key at console.mistral.ai. One code per email, and codes and credits expire on 20 December.
- **Docs:** [docs.mistral.ai](https://docs.mistral.ai)

## Football data

Nothing is pre-loaded, so pull what you need. Point at two or three sources rather than all of them. Some mixes that work well: Transfermarkt market values against FPL prices, SoccerNet commentary checked against match events, or live TfL status for Putney Bridge on the way to the ground.

Terms differ by source, so check the access column before you ship anything. The same list is in [`data/sources.csv`](data/sources.csv) for your coding agent.

| Source | What's in it | Access | Good for |
|---|---|---|---|
| [StatsBomb open data](https://github.com/statsbomb/open-data) | Events and lineups for hundreds of matches, with 360 freeze frames for some. [Euro 2024](https://www.hudl.com/blog/statsbomb-release-free-euro-2024-data) has about 3,400 events a game across 51 matches. | Free on GitHub for research and non-commercial use, under a user agreement | Anthropic, Modal |
| [Transfermarkt datasets](https://github.com/dcaribou/transfermarkt-datasets) | 12 tables: players, market values, transfers, appearances, lineups, goals and cards, attendance. 79,000+ games, refreshed weekly. | GitHub and Kaggle, built from Transfermarkt | Temporal, Anthropic |
| [Fantasy Premier League API](https://sportsapis.dev/fpl-api) | Every Premier League player's price, form, points, ownership, xG and injury news, plus fixtures with difficulty ratings. Start at `https://fantasy.premierleague.com/api/bootstrap-static/`. | Public JSON with no key. It's unofficial, so go gently. | Temporal, Lovable |
| [football-data.co.uk](https://www.football-data.co.uk/data.php) | Results, match stats and betting odds for 22 European divisions: results from 1993/94, odds from 2000/01 | Free CSV downloads; the site keeps copyright | Any challenge |
| [Wyscout public dataset](https://figshare.com/collections/Soccer_match_event_dataset/4415000) | Every event of 2017/18 in the Premier League, La Liga, Serie A, Bundesliga and Ligue 1, plus World Cup 2018 and Euro 2016 | Open on figshare (Pappalardo et al., Scientific Data) | Temporal, Anthropic |
| [SkillCorner open data](https://github.com/SkillCorner/opendata) | Broadcast tracking of every player for 10 A-League matches (2024/25), plus season physical aggregates | GitHub, MIT licence | Modal |
| [Metrica Sports sample data](https://github.com/metrica-sports/sample-data) | Anonymised sample matches with tracking and events together | GitHub | Modal |
| [SoccerNet](https://pypi.org/project/SoccerNet/) | Action and camera-shot labels for 500 broadcast matches. [SoccerNet-Caption](https://arxiv.org/abs/2304.04565) adds 36,894 timestamped commentaries over 715.9 hours. | Labels and captions download from Hugging Face with no stated licence, so they're fine to explore but not to ship on. The videos need each person's own NDA approval, so they're out for today. | Anthropic, Mistral |
| [openfootball](https://github.com/openfootball/football.json) | Fixtures and results for the big European leagues and more | Public domain, no key | AWS |
| [football-data.org](https://api.football-data.org/documentation/quickstart) | Fixtures, tables, scorers and squads for 12 competitions | Free token, 10 calls a minute, delayed scores, non-commercial | AWS |
| [TheSportsDB](https://www.thesportsdb.com/documentation) | Clubs, badges, artwork and events, plus TV channels per match | Free key `123`. TV listings need a premium key, about $9 a month. | Lovable, AWS |
| [TfL Unified API](https://api-portal.tfl.gov.uk/) | Live Tube status, arrivals and journey planning across London | Free open data; a free app key raises the limits | AWS, Mistral |



Good luck, and see you downstairs at 7:00pm.
