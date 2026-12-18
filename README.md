# Unje for Claude

[Unje](https://unje.ai.kr) collects everyone's available times and turns them into one meeting time. This plugin lets you use Unje from Claude by asking in plain language. Claude can create a scheduling link from a request like "find an hour next week for the five of us." It can show who has replied, recommend the best time and confirm it after you agree. It can also answer someone else's Unje link with your availability, checking your calendar first when a calendar connector is available.

Claude always shows you the details and asks before it submits a reply or confirms a meeting, because confirming emails attendees and cannot be undone.

## What's included

| Component | Name | What it does |
| --- | --- | --- |
| MCP server | `unje` | Connects to `https://unje.ai.kr/api/mcp` with OAuth. Tools: `list_my_meetings`, `get_meeting`, `create_meeting`, `submit_availability`, `confirm_meeting` |
| Skill | `schedule-meeting` | Turns a request into candidate dates and times, creates the meeting and returns the link to share. |
| Skill | `check-responses` | Summarises replies, recommends a time and confirms it once the organizer agrees. |
| Skill | `reply-availability` | Answers an Unje link with your own availability. |

## Install

**Claude Code**

```
/plugin marketplace add aseptichc-rgb/unje-claude-plugin
/plugin install unje@unje
```

Then run `/mcp`, choose `unje` and sign in with your Google account in the browser window that opens. Ask Claude to schedule a meeting, or call a skill directly, for example `/unje:schedule-meeting`.

**Claude desktop and web**

Install Unje from the directory under **Customize → Plugins**, or add this repository as a marketplace (`aseptichc-rgb/unje-claude-plugin`). Installing does not connect your account: open the Unje plugin's **Connectors** tab, connect Unje and sign in with Google.

## What the plugin runs and sends

- The plugin runs no local code, scripts or hooks. It contains three skills (Markdown instructions) and one remote MCP server address.
- Claude talks only to `https://unje.ai.kr/api/mcp`, over HTTPS, signed in with OAuth 2.1 and PKCE. Access tokens last one hour and refresh tokens 30 days.
- Data sent to Unje is what a scheduling request needs: meeting title, time zone, candidate dates and times, attendee count, optional venues and notification email, the respondent name and availability you approve, and the meeting you choose to confirm.
- If you ask Claude to check your calendar, Claude reads it with your own calendar connector. Only the times you approve are sent to Unje; your calendar events are not.
- How Unje stores and handles this data is described in the [privacy policy](https://unje.ai.kr/privacy). Disconnect at any time from **AI agent connections → Connected AI apps** on the Unje home page.

## Limits

Free accounts can create 5 meetings a month; paid plans have no monthly limit ([pricing](https://unje.ai.kr/billing)). Every account can create up to 30 meetings in 24 hours.

## Support

[unje.ai.kr/support](https://unje.ai.kr/support)

---

## 한국어 안내

[Unje](https://unje.ai.kr)는 여러 사람의 가능한 시간을 모아 미팅 일정을 정하는 서비스입니다. 이 플러그인을 설치하면 Claude에게 말로 미팅을 만들고, 응답을 확인하고, 일정을 확정하고, 받은 링크에 내 가능한 시간을 응답할 수 있습니다. 일정 확정과 응답 제출은 되돌리기 어렵거나 다른 사람에게 메일이 가므로 Claude가 항상 내용을 보여주고 확인을 받은 뒤 실행합니다.

**Claude Code 설치**: `/plugin marketplace add aseptichc-rgb/unje-claude-plugin` 다음 `/plugin install unje@unje`를 입력합니다. 그다음 `/mcp`에서 `unje`를 골라 Google 계정으로 로그인합니다.

**Claude 데스크톱·웹**: **Customize → Plugins**에서 Unje를 설치하거나 이 저장소를 마켓플레이스로 추가합니다. 설치한 뒤 Unje 플러그인의 **Connectors** 탭에서 Unje를 연결해야 합니다.

**연결 해제**: Unje 홈의 **AI 에이전트 연결 → 연결된 AI 앱**에서 해제합니다.

**한도**: 무료 계정은 월 5건, 유료 구독은 월 한도가 없고, 요금제와 관계없이 24시간에 30개까지 만들 수 있습니다.
