# AI Feature Design: Task Priority Suggestion

## 1. Overview

The feature suggests a priority for a newly created task based on its title. It is an assistive feature: the AI provides a recommendation, but it does not assign or change the task priority automatically.

## 2. API Design

**Endpoint:** `POST /api/ai/suggest-priority`

**Request body:**

```json
{
  "title": "Prepare the project demo for tomorrow"
}
```

**Successful response:**

```json
{
  "priority": "high"
}
```

The only accepted priority values are `low`, `medium`, and `high`. The endpoint should return an appropriate client error for invalid input and a safe server error if the AI provider fails.

## 3. Request Flow and API Key Security

1. The Front-End sends the task title to the application's Back-End endpoint.
2. The Back-End validates the input and builds the AI request.
3. The Back-End calls the AI provider using a secret API Key stored in server-side environment configuration or a secret manager.
4. The Back-End validates the provider's response before returning the limited JSON response to the Front-End.

**The AI provider API Key must never be placed in the Front-End, browser bundle, mobile app, or client-side configuration.** All provider requests must be sent from the Back-End. The key must not be committed to the repository or written to logs.

## 4. Validation

### Input validation

- Require `title` to be a string.
- Reject an empty or whitespace-only title.
- Apply a reasonable maximum length, for example 200 characters.
- Trim surrounding whitespace and reject unexpected input types.

### AI output validation

- Parse the provider response as JSON; do not trust free-form text.
- Validate the response against a schema requiring exactly one `priority` field.
- Restrict `priority` to the enum `low | medium | high`.
- Reject missing fields, extra fields, invalid enum values, and malformed JSON.
- If validation fails, do not pass the unvalidated value to the client. Return a controlled error or use a documented safe fallback such as `medium`.

Example JSON Schema:

```json
{
  "type": "object",
  "properties": {
    "priority": {
      "type": "string",
      "enum": ["low", "medium", "high"]
    }
  },
  "required": ["priority"],
  "additionalProperties": false
}
```

## 5. Risks and Mitigations

| Risk | Description | Mitigation |
|---|---|---|
| Hallucination | The AI may suggest a priority that does not match the real urgency or context. | Treat the result as a suggestion, use a constrained output, and let the user confirm or change it. |
| Privacy | Task titles may contain personal, confidential, or business-sensitive information. | Send only the minimum necessary text, avoid sending unrelated task data, redact sensitive data where practical, and follow the application's retention and provider data policies. |
| Format Error | The provider may return malformed JSON, missing fields, or an unsupported priority. | Parse and validate against the schema and enum; reject invalid output and handle provider errors safely. |

## 6. Human-in-the-Loop

The AI suggestion must not be applied without user awareness. Display the suggested priority in the task creation or review interface and let the user:

- Accept the suggested priority.
- Select a different priority.
- Ignore the suggestion and choose manually.

The user's final choice is authoritative and is the value saved with the task. The AI must not silently overwrite a priority selected by the user.

## 7. Demo Scenario

1. **Create a task:** The user enters the title, for example, “Prepare the project demo for tomorrow”.
2. **Request a suggestion:** The Front-End sends the title to `POST /api/ai/suggest-priority`. The Back-End securely calls the AI provider and validates the result.
3. **Review the result:** The interface displays the suggested priority, for example, `high`.
4. **User decision:** The user confirms `high` or changes it to `medium` or `low`.
5. **Save:** The application saves the task using the priority chosen by the user.

## 8. Final Decision

Implement AI priority suggestion as an optional, Back-End-mediated helper. Keep the API Key server-side, validate both input and output, minimize the task data sent to the provider, and require the user to make the final priority decision. This keeps the feature predictable, safer, and transparent.
