# Personal AI Assistant - n8n Workflow

An intelligent personal assistant accessible via Telegram that can manage your calendar, send emails, and retrieve contact information using conversational AI powered by OpenAI GPT-4o-mini.

## Overview

This workflow creates a sophisticated AI assistant that responds to natural language commands through Telegram. Simply message your bot to create calendar events, send emails to contacts, or look up information from your Google Sheets database - all through conversational interactions.

## Features

- **Telegram Interface**: Chat naturally with your AI assistant
- **Calendar Management**: Create Google Calendar events with natural language
- **Email Automation**: Send emails by describing who and what to send
- **Contact Database**: Retrieve contact information from Google Sheets
- **Conversation Memory**: Maintains context across multiple messages
- **Multi-Tool AI Agent**: Intelligently selects the right tool for each task
- **Personalized Responses**: Signs emails with your name automatically

## Use Cases

### Calendar Management
"Schedule a meeting with the team tomorrow at 2 PM for project review"
→ Creates Google Calendar event

### Email Sending
"Send an email to John about the quarterly report"
→ Looks up John's email, drafts and sends message

### Contact Lookup
"What's Sarah's email address?"
→ Retrieves contact info from Google Sheets

### Combined Tasks
"Create a meeting for next Monday at 10 AM and email the team about it"
→ Creates event AND sends notification emails

## Workflow Architecture

### Node Overview

1. **Telegram Trigger** - Receives messages from your Telegram bot
2. **AI Agent** - Processes requests and coordinates tool usage
3. **OpenAI Chat Model** - GPT-4o-mini for natural language understanding
4. **Simple Memory** - Maintains conversation context per chat
5. **Create an event in Google Calendar** - Calendar event creation tool
6. **Send Email** - Email sending tool (calls separate workflow)
7. **Get row(s) in sheet in Google Sheets** - Contact lookup tool
8. **Send a text message** - Sends AI response back to Telegram

### Workflow Flow

```
Telegram Message Received
    ↓
AI Agent Analyzes Request
    ↓
AI Selects Appropriate Tool(s):
    ├── Google Calendar (for events)
    ├── Send Email (for messaging)
    └── Google Sheets (for contact lookup)
    ↓
Execute Tool(s)
    ↓
AI Formulates Response
    ↓
Send Reply to Telegram
```

## Setup Instructions

### Prerequisites

- n8n instance (self-hosted or cloud)
- Telegram account
- Google account (for Calendar & Sheets)
- OpenAI API key
- Gmail account (for sending emails)

### Step 1: Create Telegram Bot

1. **Open Telegram** and search for `@BotFather`

2. **Create New Bot**
   ```
   /newbot
   ```

3. **Follow Prompts**
   - Choose bot name (e.g., "My Personal AI")
   - Choose username (e.g., "myai_assistant_bot")

4. **Save Bot Token**
   - BotFather will provide API token
   - Format: `123456789:ABCdefGHIjklMNOpqrsTUVwxyz`

5. **Get Your Chat ID**
   - Message your bot
   - Visit: `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates`
   - Find `"chat":{"id":YOUR_CHAT_ID}`

### Step 2: Configure Google Services

**Google Calendar**
1. Enable Google Calendar API in Google Cloud Console
2. Create OAuth2 credentials
3. Add credentials to n8n
4. Grant calendar access

**Google Sheets - Contact Database**
1. Create a Google Sheet with contact information
2. Recommended columns:
   ```
   Name | Email | Phone | Company | Notes
   ```
3. Share sheet with service account or use OAuth
4. Note the Sheet ID from URL

**Gmail (for Email Workflow)**
1. Enable Gmail API
2. Create OAuth2 credentials
3. Configure in the "SendEmail" sub-workflow

### Step 3: Import and Configure Workflow

1. **Import Workflow**
   ```bash
   # Import Personal AI.json into n8n
   ```

2. **Add Telegram Credentials**
   - Credential Type: Telegram API
   - Bot Token: Your BotFather token

3. **Add Google Calendar Credentials**
   - Credential Type: Google Calendar OAuth2
   - Select your primary calendar

4. **Add Google Sheets Credentials**
   - Credential Type: Google Sheets OAuth2
   - Update Document ID in "Get row(s)" node:
   ```json
   {
     "documentId": "YOUR_SHEET_ID"
   }
   ```

5. **Add OpenAI Credentials**
   - Credential Type: OpenAI API
   - API Key: Your OpenAI key
   - Model: GPT-4o-mini

6. **Configure Email Sub-Workflow**
   - Create separate "SendEmail" workflow (ID: 3kUR1CjRUOSDov3D)
   - Or update workflow ID in "Send Email" node

### Step 4: Test the Workflow

1. **Activate Workflow** in n8n

2. **Test Basic Interaction**
   ```
   You: Hello
   AI: Hi! I can help you manage your calendar, send emails, and look up contacts.
   ```

3. **Test Calendar Creation**
   ```
   You: Schedule a dentist appointment tomorrow at 3 PM
   AI: I've created a calendar event for tomorrow at 3 PM for your dentist appointment.
   ```

4. **Test Email Sending**
   ```
   You: Send an email to Jane wishing her a happy birthday
   AI: I've sent a birthday email to Jane at jane@example.com.
   ```

5. **Test Contact Lookup**
   ```
   You: What's Mike's phone number?
   AI: Mike's phone number is +1-555-0123.
   ```

## AI Agent Configuration

### System Prompt

The AI Agent is configured with this personality and capabilities:

```
You are an Event creator and email sending agent.

Tools:
- Calendar: use this to create an event.
- Google Sheet: use this to get the contact information.

Today's date is: {{ $now }}

Use this email signature:
Cheers, 
Nahin
```

### Tool Usage Intelligence

The AI automatically determines which tool(s) to use based on your request:

**Calendar Tool Triggers**
- "schedule", "create event", "book", "appointment"
- Time/date references
- Meeting-related keywords

**Email Tool Triggers**
- "send email", "email", "message", "contact"
- Recipient mentions
- Subject/content descriptions

**Sheets Tool Triggers**
- "lookup", "find", "what's", "contact info"
- Name references with info requests
- "phone number", "email address"

### Conversation Memory

Memory is managed per Telegram chat:
- Session Key: `{{ $json.message.chat.id }}`
- Remembers previous messages in the conversation
- Maintains context for follow-up questions
- Each user has separate memory

## Google Sheets Contact Structure

### Recommended Format

```
| Name          | Email                  | Phone         | Company        | Notes          |
|---------------|------------------------|---------------|----------------|----------------|
| John Smith    | john@company.com       | +1-555-0101   | Acme Corp      | Project lead   |
| Jane Doe      | jane@example.com       | +1-555-0102   | Tech Solutions | Designer       |
| Mike Johnson  | mike@startup.io        | +1-555-0103   | StartupCo      | Investor       |
```

### AI Query Examples

With this structure, the AI can handle:
- "What's John's email?" → Returns john@company.com
- "Find Jane's phone number" → Returns +1-555-0102
- "Who works at StartupCo?" → Returns Mike Johnson details
- "Get me all contact info for John" → Returns full row

## Email Workflow Integration

### Sub-Workflow Structure

The "Send Email" tool calls a separate n8n workflow with these inputs:

**Input Parameters**
```json
{
  "emailAddress": "recipient@example.com",
  "Subject": "Email subject line",
  "emailBody": "Email content with\n\nCheers,\nNahin"
}
```

### Creating the Email Sub-Workflow

1. **Create New Workflow** named "SendEmail"

2. **Add Workflow Trigger**
   - Type: Execute Workflow Trigger

3. **Add Gmail Send Node**
   ```
   To: {{ $json.emailAddress }}
   Subject: {{ $json.Subject }}
   Body: {{ $json.emailBody }}
   ```

4. **Save and Note Workflow ID**
   - Update ID in main workflow's "Send Email" node

### Email Signature

Emails automatically include:
```
Cheers,
Nahin
```

Customize in the AI Agent system prompt.

## Usage Examples

### Example 1: Schedule Meeting

**You**: "Schedule a team standup meeting tomorrow at 9 AM"

**AI Process**:
1. Extracts: tomorrow, 9 AM, team standup
2. Calls Google Calendar tool
3. Creates event with summary "team standup meeting"

**AI Response**: "I've scheduled your team standup meeting for tomorrow at 9:00 AM."

### Example 2: Send Email

**You**: "Email Sarah about the project deadline"

**AI Process**:
1. Looks up Sarah in Google Sheets
2. Retrieves email address
3. Drafts appropriate message
4. Calls email workflow

**AI Response**: "I've sent an email to Sarah at sarah@company.com regarding the project deadline."

### Example 3: Contact Lookup

**You**: "I need contact details for Mike"

**AI Process**:
1. Searches Google Sheets for "Mike"
2. Retrieves all information

**AI Response**: "Mike Johnson - Email: mike@startup.io, Phone: +1-555-0103, Company: StartupCo"

### Example 4: Multi-Step Task

**You**: "Create a client meeting next Monday at 2 PM and send invites to John and Jane"

**AI Process**:
1. Creates calendar event (Monday 2 PM)
2. Looks up John's email
3. Looks up Jane's email
4. Sends email invites to both

**AI Response**: "I've created a client meeting for next Monday at 2:00 PM and sent invitations to John (john@company.com) and Jane (jane@example.com)."

### Example 5: Follow-up Question

**You**: "Schedule a meeting with Alex tomorrow"

**AI**: "What time would you like to meet with Alex?"

**You**: "3 PM for one hour"

**AI Process**:
- Uses conversation memory
- Understands "3 PM" refers to the Alex meeting
- Creates event 3-4 PM

**AI Response**: "I've scheduled a meeting with Alex tomorrow from 3:00 PM to 4:00 PM."

## Advanced Customization

### Modify AI Personality

Edit the system prompt in "AI Agent" node:

```
You are [YOUR PERSONALITY DESCRIPTION].

Additional context:
- Your role and capabilities
- Tone and style guidelines
- Special instructions

Tools:
- Calendar: [description]
- Email: [description]
- Sheets: [description]

Email signature:
[YOUR SIGNATURE]
```

### Add More Tools

Extend capabilities by adding tool nodes:

**Weather Tool**
```javascript
// Add OpenWeatherMap API node
// Connect to AI Agent as tool
```

**Task Management**
```javascript
// Add Todoist/Notion node
// Enable task creation via chat
```

**File Search**
```javascript
// Add Google Drive search
// Enable document retrieval
```

**Web Search**
```javascript
// Add web search tool
// Enable information lookup
```

### Customize Calendar Event Details

In "Create an event in Google Calendar" node:

```json
{
  "additionalFields": {
    "attendees": ["{{ $fromAI('Attendees') }}"],
    "description": "{{ $fromAI('Description') }}",
    "location": "{{ $fromAI('Location') }}",
    "reminders": {
      "useDefault": false,
      "overrides": [
        {
          "method": "email",
          "minutes": 60
        }
      ]
    }
  }
}
```

### Multi-User Support

To support multiple users:

1. **Remove Chat ID Restriction**
   - Currently responds to any Telegram user
   - Already multi-user capable

2. **Personalize Per User**
   ```javascript
   // Add user identification
   const userId = $json.message.from.id;
   const userName = $json.message.from.first_name;
   
   // Use different sheets/calendars per user
   ```

3. **Access Control**
   ```javascript
   const allowedUsers = [123456, 789012];
   if (!allowedUsers.includes(userId)) {
     return "Unauthorized";
   }
   ```

## Security Considerations

### Bot Token Protection

⚠️ **Critical**: Never share your bot token publicly
- Store in n8n credentials (encrypted)
- Rotate if compromised
- Use BotFather to regenerate

### Privacy

- Telegram messages are end-to-end encrypted
- n8n executions may be logged
- Sensitive data passes through OpenAI API
- Consider data retention policies

### Access Control

**Recommended**:
1. Limit bot to specific users via Telegram settings
2. Implement user whitelist in workflow
3. Use separate Google accounts for production
4. Enable 2FA on all connected accounts

### API Key Security

- Store all API keys in n8n credentials
- Never hardcode in workflow
- Monitor API usage for anomalies
- Set spending limits on OpenAI account

## Troubleshooting

### Common Issues

**1. "Bot not responding"**
- **Cause**: Telegram webhook not configured or workflow inactive
- **Solution**:
  - Verify workflow is active
  - Check Telegram credentials
  - Test webhook with /getUpdates

**2. "Cannot create calendar event"**
- **Cause**: Incorrect date format or calendar permissions
- **Solution**:
  - Verify Google Calendar OAuth scopes
  - Check date parsing in AI output
  - Test with specific date/time format

**3. "Email not sending"**
- **Cause**: Sub-workflow not found or Gmail permissions
- **Solution**:
  - Verify "SendEmail" workflow exists and ID is correct
  - Check Gmail API credentials
  - Review workflow execution logs

**4. "Contact not found in sheets"**
- **Cause**: Name mismatch or sheet permissions
- **Solution**:
  - Verify exact name spelling in sheet
  - Check Google Sheets credentials
  - Test direct sheet access

**5. "AI not using tools"**
- **Cause**: Ambiguous request or tool not properly connected
- **Solution**:
  - Be more explicit in requests
  - Verify all tool nodes connected to AI Agent
  - Check tool descriptions are clear

### Debugging Steps

1. **Check Execution Logs**
   ```
   n8n UI → Executions → View details
   ```

2. **Test Each Tool Individually**
   - Manually execute tool nodes
   - Verify credentials and permissions

3. **Review AI Agent Output**
   - Check which tools AI attempted to use
   - Review AI reasoning in execution data

4. **Validate Input Data**
   - Ensure Telegram message format is correct
   - Check data passing between nodes

## Performance & Costs

### API Costs Per Interaction

**OpenAI (GPT-4o-mini)**
- Simple query: ~$0.0001-0.0005
- Complex multi-tool: ~$0.001-0.005

**Google APIs**
- Calendar/Sheets: Free (within quotas)
- Gmail: Free (within quotas)

**Telegram**
- Free (unlimited messages)

### Monthly Cost Estimates

**Light Use (50 interactions/month)**
- Cost: ~$0.05-0.25/month
- Negligible for most users

**Medium Use (500 interactions/month)**
- Cost: ~$0.50-2.50/month
- Still very affordable

**Heavy Use (2000 interactions/month)**
- Cost: ~$2-10/month
- Comparable to premium productivity apps

### Optimization Tips

1. **Reduce Token Usage**
   - Shorten system prompt if possible
   - Use GPT-4o-mini (already configured)
   - Implement caching for common queries

2. **Batch Operations**
   - Combine multiple requests in one message
   - AI can handle multiple tasks per interaction

3. **Monitor Costs**
   - Set OpenAI usage limits
   - Review monthly API billing
   - Track tokens used per execution

## Best Practices

### Writing Effective Commands

✅ **DO:**
- Be specific about dates/times: "tomorrow at 3 PM" not "soon"
- Use full names for contacts: "John Smith" not "John"
- Include all relevant details in one message
- Follow up naturally if AI asks for clarification

❌ **DON'T:**
- Use ambiguous time references: "later", "sometime"
- Expect AI to remember people from weeks ago
- Send half-formed requests without context
- Use abbreviations AI hasn't learned

### Maintaining Contact Database

✅ **DO:**
- Keep Google Sheet updated regularly
- Use consistent name formatting
- Include all relevant contact fields
- Remove outdated contacts

❌ **DON'T:**
- Use multiple sheets for contacts (pick one)
- Have duplicate entries
- Leave critical fields blank
- Use nicknames without full names

### Calendar Management

✅ **DO:**
- Specify duration if longer than 1 hour
- Include meeting description/purpose
- Mention timezone if traveling
- Review created events in Google Calendar

❌ **DON'T:**
- Rely solely on AI for critical appointments
- Skip confirmation of important meetings
- Forget to check for conflicts manually
- Use vague event titles

## Privacy & Data Handling

### Data Flow

1. **Telegram → n8n**: Messages transmitted via Telegram API (encrypted)
2. **n8n → OpenAI**: Message content sent for processing
3. **OpenAI → n8n**: AI response returned
4. **n8n → Google**: Calendar/Sheets operations
5. **n8n → Telegram**: Response sent back to you

### Data Retention

**OpenAI**: May retain data for 30 days for abuse monitoring
**n8n**: Execution logs (configure retention period)
**Google**: Calendar events and sheet data persist
**Telegram**: Messages stored on Telegram servers

### Compliance

- **GDPR**: If in EU, ensure compliance with data requests
- **Data Minimization**: Only store necessary contact info
- **Access Control**: Limit who can use the bot
- **Data Export**: Can export all data from Google services

## Advanced Features

### Adding Natural Language Date Parsing

Enhance date handling with additional context:

```javascript
// In AI Agent system prompt
"When parsing dates:
- Today is {{ $now }}
- Current timezone: [YOUR_TIMEZONE]
- Week starts on Monday
- Business hours: 9 AM - 5 PM"
```

### Multi-Language Support

The AI can understand multiple languages:

```javascript
// System prompt addition
"Respond in the same language as the user's message.
Supported languages: English, Spanish, German, French"
```

### Voice Message Support

Add voice transcription:

1. Add "Telegram Trigger" node for voice messages
2. Add speech-to-text service (OpenAI Whisper)
3. Connect to existing AI Agent

### Scheduled Reminders

Create recurring tasks:

```
You: "Remind me every Monday at 9 AM about team standup"
AI: Creates weekly recurring calendar event with reminders
```

## Future Enhancements

### Planned Features

- [ ] Task management integration (Todoist, Notion)
- [ ] Expense tracking and logging
- [ ] Meeting notes generation
- [ ] Document summarization
- [ ] Weather and news briefings
- [ ] Travel planning assistance
- [ ] Smart home integration
- [ ] File organization in Google Drive

### Community Contributions

To extend this workflow:
1. Fork the workflow in n8n
2. Add new tool nodes
3. Update AI system prompt with tool descriptions
4. Test thoroughly
5. Share improvements with community

## Support & Resources

### Documentation
- n8n Docs: https://docs.n8n.io
- Telegram Bot API: https://core.telegram.org/bots/api
- OpenAI API: https://platform.openai.com/docs
- Google Calendar API: https://developers.google.com/calendar
- Google Sheets API: https://developers.google.com/sheets/api

### Community
- n8n Community: https://community.n8n.io
- n8n Discord: Official Discord server
- Telegram Bot Developers: @BotDevelopers

### Getting Help
- Check n8n execution logs for errors
- Review Google API quota limits
- Verify all credentials are current
- Test each tool independently
- Ask in n8n community forums

## Changelog

### Version 1.0 (Current)
- Initial release
- Telegram interface with AI agent
- Google Calendar integration
- Email sending capability
- Contact lookup from Google Sheets
- Conversation memory

### Planned Updates
- Voice message support
- Multi-language enhancement
- Additional productivity tools
- Improved error handling
- Usage analytics dashboard

---

**Created by**: Nahin Binte Wohab  
**Last Updated**: January 2026  
**Workflow ID**: R8D5O2fSWs3Eu4is  
**Version**: 1.0  
**Status**: Production Ready  
**License**: Personal Use

## Quick Start Checklist

- [ ] Create Telegram bot with BotFather
- [ ] Import workflow to n8n
- [ ] Add Telegram credentials
- [ ] Configure Google Calendar OAuth
- [ ] Set up Google Sheets with contacts
- [ ] Add Google Sheets credentials
- [ ] Add OpenAI API key
- [ ] Create SendEmail sub-workflow
- [ ] Test basic chat interaction
- [ ] Test calendar event creation
- [ ] Test contact lookup
- [ ] Test email sending
- [ ] Activate workflow
- [ ] Start using your AI assistant!

**You're ready to go! Message your bot and start automating your life. 🚀**