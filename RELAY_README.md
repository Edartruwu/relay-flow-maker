# Relay Workflow Automation Platform - LLM Documentation

> Comprehensive documentation for AI assistants to understand and create complete workflows in the Relay platform.

## Table of Contents

1. [Platform Overview](#platform-overview)
2. [Workflow Structure](#workflow-structure)
3. [Triggers](#triggers)
4. [Nodes](#nodes)
5. [Channels](#channels)
6. [Agent Tools](#agent-tools)
7. [Context and Variables](#context-and-variables)
8. [Complete Workflow Examples](#complete-workflow-examples)
9. [Best Practices](#best-practices)

---

## Platform Overview

**Relay** is a production-grade workflow automation platform built in Go using Clean Architecture principles. It enables multi-tenant workflow orchestration with:

- **Multi-channel messaging** (WhatsApp, Instagram, Telegram, SMS, Email, WebChat)
- **AI agent integration** (OpenAI, Anthropic Claude, Google Gemini)
- **Database operations** (PostgreSQL, MySQL, SQL Server, SQLite)
- **Cloud storage** (Google Cloud Storage, AWS S3, Azure Blob Storage)
- **File storage** (SharePoint, OneDrive, Google Drive)
- **HTTP/REST API** integration
- **Agent memory** with conversation persistence
- **Parallel execution** support
- **Error handling** and retry logic

**Tech Stack:**

- Language: Go 1.24.4
- Web Framework: Fiber v2
- Database: PostgreSQL (primary), MySQL, SQL Server, SQLite
- Expression Engine: Google CEL
- Scheduling: robfig/cron, Redis-based delay scheduler

---

## Workflow Structure

### Basic Workflow Schema

```json
{
  "id": "uuid",
  "tenant_id": "tenant-uuid",
  "name": "Workflow Name",
  "description": "Workflow description",
  "is_active": true,
  "trigger": {
    "type": "WEBHOOK | SCHEDULE | CHANNEL_WEBHOOK | MANUAL",
    "config": {},
    "filters": {}
  },
  "nodes": [
    {
      "id": "node_1",
      "name": "Descriptive Name",
      "alias": "human_readable_reference",
      "type": "NODE_TYPE",
      "config": {},
      "on_success": ["node_2", "node_3"],
      "on_failure": ["error_handler"],
      "timeout": 60
    }
  ]
}
```

### Node Result Structure

Each node produces:

```json
{
  "node_id": "node_1",
  "node_name": "Process Data",
  "success": true,
  "output": {}, // Final result (goes to workflow.output)
  "context_updates": {}, // Data for downstream nodes (goes to context.nodes.*)
  "metadata": {}, // Internal data (logs, debug info)
  "error": "",
  "duration_ms": 150,
  "timestamp": "2025-01-15T10:30:00Z"
}
```

---

## Triggers

### 1. WEBHOOK Trigger

HTTP webhook endpoint that accepts external requests.

**Configuration:**

```json
{
  "type": "WEBHOOK",
  "config": {
    "mode": "sync", // "sync" or "async"
    "timeout_seconds": 30, // For sync mode
    "api_key_required": true
  }
}
```

**Trigger Data:**

```json
{
  "trigger": {
    "type": "WEBHOOK",
    "body": {}, // Request body
    "headers": {}, // Request headers
    "query": {}, // Query parameters
    "path_params": {}, // Path parameters
    "method": "POST",
    "url": "/webhook/path"
  }
}
```

**Authentication:**

- API key via `X-API-Key` header or `Bearer` token
- Configured at tenant level

---

### 2. SCHEDULE Trigger

Cron-based scheduling for periodic execution.

**Configuration:**

```json
{
  "type": "SCHEDULE",
  "config": {
    "cron": "0 9 * * MON-FRI", // Every weekday at 9 AM
    "timezone": "America/New_York"
  }
}
```

**Cron Examples:**

- `"0 0 * * *"` - Daily at midnight
- `"*/5 * * * *"` - Every 5 minutes
- `"0 9 * * 1"` - Every Monday at 9 AM
- `"0 0 1 * *"` - First day of every month

**Trigger Data:**

```json
{
  "trigger": {
    "type": "SCHEDULE",
    "scheduled_time": "2025-01-15T09:00:00Z",
    "cron": "0 9 * * MON-FRI"
  }
}
```

---

### 3. CHANNEL_WEBHOOK Trigger

Triggered by incoming messages from communication channels.

**Configuration:**

```json
{
  "type": "CHANNEL_WEBHOOK",
  "filters": {
    "channel_ids": ["channel-uuid-1", "channel-uuid-2"]
  }
}
```

**Trigger Data:**

```json
{
  "trigger": {
    "type": "CHANNEL_WEBHOOK",
    "body": {
      "channel_id": "channel-uuid",
      "sender_id": "+51987654321",
      "recipient_id": "+51123456789",
      "text": "User message",
      "message_type": "text",
      "timestamp": "2025-01-15T10:30:00Z",
      "metadata": {
        "platform": "WHATSAPP",
        "message_id": "wamid.xxx"
      }
    }
  }
}
```

---

### 4. MANUAL Trigger

Manually triggered workflows (via API or UI).

**Configuration:**

```json
{
  "type": "MANUAL",
  "config": {}
}
```

**Trigger Data:**

```json
{
  "trigger": {
    "type": "MANUAL",
    "input": {}, // Custom input data
    "user_id": "user-uuid"
  }
}
```

---

## Nodes

### Node Categories

1. **AI**: AI_AGENT
2. **Integration**: HTTP, SEND_MESSAGE
3. **Data**: TRANSFORM, FILTER, VALIDATE, MERGE, SET_CONTEXT
4. **Logic**: CONDITION, SWITCH, LOOP, ERROR_HANDLER
5. **Control**: DELAY, BUFFER, SUB_WORKFLOW, HTTP_RESPONSE
6. **Agent Memory**: AGENT_GET_MESSAGES, AGENT_ADD_MESSAGE, AGENT_UPDATE_SESSION_CONTEXT, AGENT_DELETE_MESSAGES, AGENT_CLEAR_MEMORY, AGENT_MESSAGE_STATS, AGENT_CLEANUP_SESSIONS
7. **Database**: SQL
8. **Storage**: CLOUD_STORAGE, FILE_STORAGE
9. **Utility**: ACTION

---

### AI Nodes

#### AI_AGENT

Execute AI tasks with LLM models (OpenAI, Claude, Gemini).

**Configuration:**

```json
{
  "type": "AI_AGENT",
  "config": {
    "provider": "openai | anthropic | google",
    "model": "gpt-4 | gpt-4-turbo | gpt-3.5-turbo | claude-3-opus | claude-3-sonnet | gemini-pro",
    "credential_id": "credential-uuid",
    "system_prompt": "You are a helpful assistant that...",
    "prompt": "Generate a summary of {{trigger.body.text}}",
    "temperature": 0.7,
    "max_tokens": 1000,
    "use_memory": false,
    "max_auto_iterations": 3,
    "tools": ["tool-uuid-1", "tool-uuid-2"],
    "metadata": {}
  }
}
```

**With Memory Enabled:**

```json
{
  "use_memory": true,
  "max_auto_iterations": 3,
  "max_total_iterations": 10
}
```

**Output:**

```json
{
  "output": {
    "response": "AI generated response",
    "model": "gpt-4",
    "tokens_used": 250,
    "finish_reason": "stop"
  },
  "context_updates": {
    "ai_response": "AI generated response"
  }
}
```

---

### Integration Nodes

#### HTTP

Make HTTP/REST API calls.

**Configuration:**

```json
{
  "type": "HTTP",
  "config": {
    "method": "GET | POST | PUT | PATCH | DELETE",
    "url": "https://api.example.com/endpoint",
    "credential_id": "credential-uuid",
    "headers": {
      "Content-Type": "application/json",
      "X-Custom-Header": "value"
    },
    "body": {
      "user_id": "{{trigger.body.user_id}}",
      "action": "process"
    },
    "timeout": 30,
    "retry_on_failure": true,
    "max_retries": 3,
    "success_codes": [200, 201, 202, 204]
  }
}
```

**Output:**

```json
{
  "output": {
    "status_code": 200,
    "body": {},
    "headers": {}
  },
  "context_updates": {
    "api_response": {}
  }
}
```

---

#### SEND_MESSAGE

Send messages via communication channels.

**Configuration:**

```json
{
  "type": "SEND_MESSAGE",
  "config": {
    "channel_id": "{{trigger.body.channel_id}}",
    "recipient_id": "+51987654321",
    "text": "Hello {{trigger.body.user_name}}, your order is ready!",
    "message_type": "text | image | document | audio | video",
    "attachments": [
      {
        "type": "image",
        "url": "https://example.com/image.jpg"
      }
    ]
  }
}
```

**Output:**

```json
{
  "output": {
    "message_id": "msg-uuid",
    "status": "sent",
    "timestamp": "2025-01-15T10:30:00Z"
  }
}
```

---

### Data Nodes

#### TRANSFORM

Map and transform data fields.

**Configuration:**

```json
{
  "type": "TRANSFORM",
  "config": {
    "mappings": {
      "user_name": "{{trigger.body.name}}",
      "user_email": "{{trigger.body.email}}",
      "processed_at": "{{now}}",
      "full_name": "{{trigger.body.first_name}} {{trigger.body.last_name}}"
    }
  }
}
```

**Output:**

```json
{
  "context_updates": {
    "user_name": "John Doe",
    "user_email": "john@example.com",
    "processed_at": "2025-01-15T10:30:00Z",
    "full_name": "John Doe"
  }
}
```

---

#### FILTER

Filter arrays based on conditions using CEL expressions.

**Configuration:**

```json
{
  "type": "FILTER",
  "config": {
    "items": "trigger.body.items",
    "condition": "item.price > 100 && item.status == 'active'",
    "item_var": "item",
    "index_var": "index",
    "output_mode": "matching | non_matching | both | count",
    "limit": 100,
    "fail_on_error": false
  }
}
```

**CEL Examples:**

- `"item.price > 100"`
- `"item.status == 'active' && item.quantity > 0"`
- `"item.name.contains('premium')"`
- `"item.created_at > '2025-01-01'"`

**Output:**

```json
{
  "output": {
    "matched": [],
    "unmatched": [],
    "count": 10
  },
  "context_updates": {
    "filtered_items": []
  }
}
```

---

#### VALIDATE

Validate input data against rules.

**Configuration:**

```json
{
  "type": "VALIDATE",
  "config": {
    "schema": {
      "email": "required,email",
      "age": "number,min:18",
      "name": "required,string",
      "phone": "required,phone"
    },
    "fail_on_error": true
  }
}
```

**Validation Rules:**

- `required` - Field must exist
- `email` - Valid email format
- `phone` - Valid phone format
- `number` - Must be numeric
- `string` - Must be string
- `min:X` - Minimum value/length
- `max:X` - Maximum value/length

**Output:**

```json
{
  "output": {
    "valid": true,
    "errors": {}
  }
}
```

---

#### MERGE

Combine data from multiple sources.

**Configuration:**

```json
{
  "type": "MERGE",
  "config": {
    "sources": ["node_1", "node_2", "node_3"],
    "merge_mode": "combine | wait_all | first | race",
    "merge_strategy": "shallow | deep | array | custom",
    "conflict_strategy": "first | last | priority | merge",
    "array_strategy": "concat | unique | intersect | first",
    "flatten_arrays": false,
    "require_all": false,
    "min_sources": 2,
    "timeout_seconds": 30,
    "include_fields": ["id", "name", "email"],
    "exclude_fields": ["password", "internal_id"],
    "field_mapping": {
      "node_1.user_id": "id",
      "node_2.name": "full_name"
    },
    "keep_source_info": false,
    "output_format": "merged | separate | both",
    "include_stats": false
  }
}
```

**Output:**

```json
{
  "output": {
    "merged": {},
    "separate": {
      "node_1": {},
      "node_2": {}
    },
    "stats": {
      "sources_merged": 2,
      "conflicts_resolved": 3
    }
  }
}
```

---

#### SET_CONTEXT

Set workflow context variables.

**Configuration:**

```json
{
  "type": "SET_CONTEXT",
  "config": {
    "variables": {
      "user_id": "{{trigger.body.user_id}}",
      "status": "active",
      "processed": true,
      "timestamp": "{{now}}"
    },
    "merge_strategy": "merge | replace | append"
  }
}
```

---

### Logic Nodes

#### CONDITION

Branch workflow based on conditions.

**Configuration:**

```json
{
  "type": "CONDITION",
  "config": {
    "condition_type": "equals | contains | exists | regex",
    "field": "trigger.body.status",
    "value": "active",
    "case_insensitive": false
  },
  "on_success": ["node_if_true"],
  "on_failure": ["node_if_false"]
}
```

---

#### SWITCH

Route to different nodes based on value.

**Configuration:**

```json
{
  "type": "SWITCH",
  "config": {
    "field": "trigger.body.event_type",
    "cases": {
      "user.created": "send_welcome",
      "user.deleted": "send_goodbye",
      "user.updated": "send_notification",
      "default": "log_event"
    }
  }
}
```

---

#### LOOP

Iterate over arrays or collections.

**Configuration:**

```json
{
  "type": "LOOP",
  "config": {
    "iterate_over": "trigger.body.items",
    "item_var": "item",
    "index_var": "index",
    "body_node": "process_item",
    "max_iterations": 1000
  }
}
```

**Context during loop:**

```json
{
  "item": {}, // Current item
  "index": 0, // Current index
  "loop": {
    "total": 10,
    "current": 1
  }
}
```

---

#### ERROR_HANDLER

Catch and handle errors with retry and fallback logic.

**Configuration:**

```json
{
  "type": "ERROR_HANDLER",
  "config": {
    "catch_from": "previous | all | node_id",
    "enable_retry": true,
    "max_retries": 3,
    "retry_delay_ms": 1000,
    "retry_backoff": true,
    "retry_only_on_codes": [500, 502, 503, 504],
    "continue_on_error": true,
    "transform_error": false,
    "default_output": {
      "status": "failed",
      "fallback": true
    },
    "log_error": true,
    "store_error": true,
    "error_mapping": {
      "error_code": "error.code",
      "error_message": "error.message"
    },
    "custom_message": "Operation failed: {{error.message}}",
    "handle_only_if": "error.status_code >= 500",
    "ignore_error_types": ["validation", "not_found"]
  }
}
```

---

### Control Nodes

#### DELAY

Pause workflow execution.

**Configuration:**

```json
{
  "type": "DELAY",
  "config": {
    "duration": "5m",
    "duration_ms": 5000,
    "duration_seconds": 300
  }
}
```

**Duration formats:**

- `"5s"` - 5 seconds
- `"10m"` - 10 minutes
- `"1h"` - 1 hour
- `"2h30m"` - 2 hours 30 minutes

---

#### BUFFER

Collect and buffer messages before processing.

**Configuration:**

```json
{
  "type": "BUFFER",
  "config": {
    "buffer_key": "channel_{{trigger.body.channel_id}}",
    "buffer_strategy": "count | time | count_or_time | manual",
    "max_messages": 10,
    "time_window_seconds": 300,
    "output_format": "array | concatenated | structured",
    "separator": "\n---\n",
    "clear_after_flush": true,
    "include_metadata": true,
    "action": "add | flush | peek | clear"
  }
}
```

---

#### SUB_WORKFLOW

Execute another workflow as a sub-workflow.

**Configuration:**

```json
{
  "type": "SUB_WORKFLOW",
  "config": {
    "workflow_id": "workflow-uuid",
    "workflow_name": "my-workflow",
    "input_mapping": {
      "user_id": "{{trigger.body.user_id}}",
      "action": "process"
    },
    "output_mapping": {
      "result": "output.result",
      "status": "output.status"
    },
    "wait_for_completion": true,
    "pass_trigger_data": false,
    "isolate_context": true,
    "timeout_seconds": 300,
    "on_subworkflow_error": "fail | continue | return_error"
  }
}
```

---

#### HTTP_RESPONSE

Format HTTP response for synchronous webhooks.

**Configuration:**

```json
{
  "type": "HTTP_RESPONSE",
  "config": {
    "status_code": 200,
    "body": {
      "text": "Hello {{trigger.body.user_name}}!",
      "quick_replies": ["Help", "More info"]
    },
    "headers": {
      "Content-Type": "application/json",
      "X-Custom-Header": "value"
    },
    "format": "json | text | xml"
  }
}
```

---

### Agent Memory Nodes

#### AGENT_GET_MESSAGES

Retrieve messages from agent conversation.

**Configuration:**

```json
{
  "type": "AGENT_GET_MESSAGES",
  "config": {
    "session_id": "{{trigger.body.sender_id}}",
    "tenant_id": "{{trigger.tenant_id}}",
    "role": "user | assistant | system | tool",
    "limit": 50,
    "search_content": "appointment",
    "model_used": "gpt-4",
    "has_tool_calls": true,
    "output_format": "full | summary | text_only",
    "date_from": "2025-01-01T00:00:00Z",
    "date_to": "2025-12-31T23:59:59Z"
  }
}
```

**Output:**

```json
{
  "output": {
    "messages": [
      {
        "role": "user",
        "content": "Hello",
        "timestamp": "2025-01-15T10:30:00Z"
      }
    ],
    "count": 10
  }
}
```

---

#### AGENT_ADD_MESSAGE

Add a message to agent conversation.

**Configuration:**

```json
{
  "type": "AGENT_ADD_MESSAGE",
  "config": {
    "tenant_id": "{{trigger.tenant_id}}",
    "session_id": "{{trigger.body.sender_id}}",
    "role": "user | assistant | system | tool",
    "content": "Hello! Your appointment is scheduled for {{appointment_time}}",
    "name": "send_reminder",
    "message_type": "text | image | document | audio | video",
    "metadata": {
      "source": "workflow",
      "automated": true
    }
  }
}
```

---

#### AGENT_UPDATE_SESSION_CONTEXT

Update session context variables.

**Configuration:**

```json
{
  "type": "AGENT_UPDATE_SESSION_CONTEXT",
  "config": {
    "session_id": "{{trigger.body.sender_id}}",
    "context_updates": {
      "is_meet_scheduled": true,
      "recontact_times": "{{context.recontact_times | default 0 | add 1}}",
      "last_contact_at": "{{now}}"
    },
    "merge": true
  }
}
```

---

#### AGENT_DELETE_MESSAGES

Delete messages from conversation.

**Configuration:**

```json
{
  "type": "AGENT_DELETE_MESSAGES",
  "config": {
    "session_id": "{{trigger.body.sender_id}}",
    "keep_system_prompt": true
  }
}
```

---

#### AGENT_CLEAR_MEMORY

Clear agent conversation memory.

**Configuration:**

```json
{
  "type": "AGENT_CLEAR_MEMORY",
  "config": {
    "session_id": "{{trigger.body.sender_id}}"
  }
}
```

---

#### AGENT_MESSAGE_STATS

Get statistics about agent messages.

**Configuration:**

```json
{
  "type": "AGENT_MESSAGE_STATS",
  "config": {
    "session_id": "{{trigger.body.sender_id}}",
    "date_from": "2025-01-01T00:00:00Z",
    "date_to": "2025-12-31T23:59:59Z"
  }
}
```

**Output:**

```json
{
  "output": {
    "total_messages": 100,
    "by_role": {
      "user": 50,
      "assistant": 48,
      "system": 2
    },
    "tokens_used": 10000,
    "first_message": "2025-01-01T00:00:00Z",
    "last_message": "2025-01-15T10:30:00Z"
  }
}
```

---

#### AGENT_CLEANUP_SESSIONS

Cleanup old or inactive sessions.

**Configuration:**

```json
{
  "type": "AGENT_CLEANUP_SESSIONS",
  "config": {
    "tenant_id": "{{trigger.tenant_id}}",
    "inactive_minutes": 2880,
    "inactive_seconds": 172800,
    "channel_id": "{{trigger.body.channel_id}}",
    "context_filters": [
      {
        "key": "is_meet_scheduled",
        "operator": "eq",
        "value": false
      },
      {
        "key": "recontact_times",
        "operator": "gte",
        "value": 3
      }
    ],
    "keep_system_prompt": true
  }
}
```

**Context Filter Operators:**

- `eq` - Equals
- `ne` - Not equals
- `gt` - Greater than
- `gte` - Greater than or equal
- `lt` - Less than
- `lte` - Less than or equal

---

### Database Nodes

#### SQL

Execute SQL queries on databases.

**Configuration:**

```json
{
  "type": "SQL",
  "config": {
    "database_engine": "postgres | mysql | mariadb | sqlserver | sqlite",
    "credential_id": "credential-uuid",
    "query_type": "select | insert | update | delete | raw",
    "query": "SELECT * FROM users WHERE id = :user_id",
    "parameters": {
      "user_id": "{{trigger.body.user_id}}",
      "status": "active"
    },
    "output_format": "array | first | count | values",
    "timeout": 30,
    "max_rows": 1000,
    "fail_on_empty": false,
    "use_transaction": false,
    "return_last_insert_id": false
  }
}
```

**Query Examples:**

```sql
-- Named parameters
SELECT * FROM users WHERE id = :user_id AND status = :status

-- Insert
INSERT INTO users (name, email) VALUES (:name, :email)

-- Update
UPDATE users SET status = :status WHERE id = :user_id

-- Delete
DELETE FROM users WHERE id = :user_id
```

**Output:**

```json
{
  "output": {
    "rows": [],
    "count": 10,
    "last_insert_id": 123
  }
}
```

---

### Storage Nodes

#### CLOUD_STORAGE

Upload, download, and manage files in cloud storage.

**Configuration:**

```json
{
  "type": "CLOUD_STORAGE",
  "config": {
    "provider": "gcs | s3 | azure",
    "credential_id": "credential-uuid",
    "operation": "upload | download | list | delete | get_metadata | generate_signed_url | copy | move",
    "bucket_name": "my-bucket",
    "file_path": "documents/{{trigger.body.filename}}",
    "local_file_url": "{{node_1.output.file_url}}",
    "file_content_base64": "{{node_1.output.file_base64}}",
    "content_type": "application/pdf",
    "prefix": "documents/",
    "max_results": 100,
    "signed_url_expiry_minutes": 60,
    "destination_path": "backup/file.pdf",
    "make_public": false,
    "metadata": {
      "author": "{{trigger.body.user_name}}",
      "version": "1.0"
    }
  }
}
```

**Output:**

```json
{
  "output": {
    "file_url": "https://storage.googleapis.com/bucket/file.pdf",
    "signed_url": "https://...",
    "metadata": {},
    "size": 1024000
  }
}
```

---

#### FILE_STORAGE

Manage files in SharePoint and Google Drive.

**Configuration:**

```json
{
  "type": "FILE_STORAGE",
  "config": {
    "provider": "sharepoint | google_drive",
    "credential_id": "credential-uuid",
    "operation": "upload | download | list | delete | get_metadata | generate_link | copy | move | create_folder | search",

    "site_id": "contoso.sharepoint.com,abc123,xyz789",
    "drive_id": "b!xyz123...",
    "library_name": "Documents",

    "parent_folder_id": "1A2B3C4D5E6F7G8H9I",
    "drive_type": "my_drive | shared_drive",
    "shared_drive_id": "0A1B2C3D4E5F6G",

    "file_path": "/Documents/{{trigger.body.filename}}",
    "file_id": "1A2B3C4D5E6F7G8H9I",
    "file_name": "{{trigger.body.filename}}",
    "folder_path": "/Documents/Uploads",
    "destination_path": "/Documents/Archive/file.pdf",

    "file_content_base64": "{{trigger.body.file_content}}",
    "local_file_url": "https://example.com/file.pdf",
    "content_type": "application/pdf",

    "prefix": "/Documents",
    "max_results": 100,
    "query": "name contains 'report'",

    "folder_name": "New Folder",

    "link_permission": "read | write | comment",
    "link_type": "view | edit | embed",
    "link_expiry_hours": 24,

    "output_format": "metadata_only | base64 | url",
    "include_content": false,

    "metadata": {
      "department": "Sales",
      "project": "Q1-2024"
    }
  }
}
```

---

### Utility Nodes

#### ACTION

Execute custom actions.

**Configuration:**

```json
{
  "type": "ACTION",
  "config": {
    "action_type": "console_log | set_context",
    "message": "Processing user: {{trigger.body.user_id}}",
    "context": {
      "user_id": "{{trigger.body.user_id}}"
    },
    "print_input": false
  }
}
```

---

## Channels

### Channel Types

1. **WHATSAPP** - WhatsApp Business API
2. **INSTAGRAM** - Instagram Messaging
3. **TELEGRAM** - Telegram Bot
4. **INFOBIP** - Infobip multi-channel
5. **EMAIL** - Email messaging
6. **SMS** - SMS messaging
7. **WEBCHAT** - Web chat widget
8. **VOICE** - Voice calls
9. **TEST_HTTP** - Testing channel

---

### WhatsApp Channel

**Configuration:**

```json
{
  "type": "WHATSAPP",
  "config": {
    "provider": "meta | twilio | infobip",
    "phone_number_id": "1234567890",
    "business_account_id": "1234567890",
    "access_token": "EAAxxxxx",
    "app_secret": "secret",
    "webhook_verify_token": "verify_token",
    "api_version": "v24.0",
    "buffer_enabled": true,
    "buffer_time_seconds": 5,
    "buffer_reset_on_message": true
  }
}
```

**Features:**

- Text messages
- Images, audio, video, documents
- Interactive messages (buttons, lists)
- Templates
- Location sharing
- Contact sharing
- Max message length: 4096 characters
- Max attachment size: 16MB

**Incoming Message Format:**

```json
{
  "channel_id": "channel-uuid",
  "sender_id": "+51987654321",
  "recipient_id": "+51123456789",
  "text": "User message",
  "message_type": "text",
  "timestamp": "2025-01-15T10:30:00Z",
  "metadata": {
    "platform": "WHATSAPP",
    "message_id": "wamid.xxx"
  }
}
```

---

### Instagram Channel

**Configuration:**

```json
{
  "type": "INSTAGRAM",
  "config": {
    "provider": "meta",
    "app_id": "1234567890",
    "page_id": "1234567890",
    "page_token": "EAAxxxxx",
    "app_secret": "secret",
    "verify_token": "verify_token",
    "instagram_business_account_id": "1234567890",
    "buffer_enabled": true,
    "buffer_time_seconds": 5
  }
}
```

**Features:**

- Text messages
- Images and videos
- Quick replies
- Reactions
- Threads
- Max message length: 1000 characters
- Max attachment size: 8MB

---

### Telegram Channel

**Configuration:**

```json
{
  "type": "TELEGRAM",
  "config": {
    "provider": "telegram",
    "bot_token": "123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11",
    "bot_username": "my_bot",
    "webhook_secret": "secret"
  }
}
```

**Features:**

- Text messages
- Images, audio, video, documents
- Buttons
- Location sharing
- Contact sharing
- Threads
- Max message length: 4096 characters
- Max attachment size: 50MB

---

### Email Channel

**Configuration:**

```json
{
  "type": "EMAIL",
  "config": {
    "provider": "sendgrid | ses | smtp",
    "from_email": "noreply@example.com",
    "from_name": "Company Name",
    "api_key": "SG.xxxxx",
    "smtp_host": "smtp.gmail.com",
    "smtp_port": 587,
    "smtp_username": "user@example.com",
    "smtp_password": "password",
    "use_tls": true
  }
}
```

**Features:**

- Text and HTML messages
- Attachments
- Templates
- Threads
- Max message length: 100000 characters
- Max attachment size: 25MB

---

### SMS Channel

**Configuration:**

```json
{
  "type": "SMS",
  "config": {
    "provider": "twilio | infobip | nexmo",
    "api_key": "xxxxx",
    "api_secret": "xxxxx",
    "sender": "+1234567890"
  }
}
```

**Features:**

- Text only
- Max message length: 160 characters (or 1600 for concatenated)

---

## Agent Tools

### Tool Types

1. **HTTP** - HTTP/REST API calls
2. **INTERNAL** - Internal system functions
3. **GOOGLE_CALENDAR** - Google Calendar integration
4. **SLACK** - Slack integration
5. **DATABASE** - Database queries
6. **CALENDLY** - Calendly integration

---

### HTTP Tool

**Configuration:**

```json
{
  "type": "HTTP",
  "name": "Get User Data",
  "description": "Retrieve user information from API",
  "config": {
    "method": "GET | POST | PUT | DELETE",
    "url": "https://api.example.com/users",
    "headers": {
      "Content-Type": "application/json"
    },
    "credential_id": "credential-uuid",
    "response_path": "$.data.user",
    "retry_on_failure": true,
    "max_retries": 3,
    "timeout_seconds": 30
  },
  "parameters": [
    {
      "name": "user_id",
      "description": "User ID to fetch",
      "type": "string",
      "required": true,
      "source": "agent"
    }
  ]
}
```

**Parameter Sources:**

- `agent` - Provided by AI agent
- `context` - From workflow context

---

### Calendly Tool

**Configuration:**

```json
{
  "type": "CALENDLY",
  "name": "Schedule Meeting",
  "description": "Schedule a meeting via Calendly",
  "config": {
    "api_key": "xxxxx",
    "event_type_uuid": "event-uuid",
    "timezone": "America/New_York",
    "timeout_seconds": 30
  },
  "parameters": [
    {
      "name": "invitee_email",
      "description": "Email of the invitee",
      "type": "string",
      "required": true,
      "source": "agent"
    },
    {
      "name": "invitee_name",
      "description": "Name of the invitee",
      "type": "string",
      "required": true,
      "source": "agent"
    },
    {
      "name": "start_time",
      "description": "Start time in ISO 8601 format",
      "type": "string",
      "required": true,
      "source": "agent"
    }
  ]
}
```

---

## Context and Variables

### Context Structure

```json
{
  "trigger": {}, // Original trigger data
  "nodes": {
    "node_1": {}, // Node 1 context updates
    "node_2": {} // Node 2 context updates
  },
  "workflow": {}, // Workflow-level variables
  "session": {} // Session context (for agent memory)
}
```

---

### Variable References

**Syntax:** `{{path.to.value}}`

**Examples:**

- `{{trigger.body.user_id}}` - Access trigger data
- `{{nodes.node_1.user_name}}` - Access node output
- `{{workflow.tenant_id}}` - Access workflow data
- `{{session.user_name}}` - Access session data
- `{{now}}` - Current timestamp

**Filters (Jinja2-style):**

- `{{value | default('default')}}` - Default value
- `{{number | add(5)}}` - Add to number
- `{{string | upper}}` - Uppercase
- `{{string | lower}}` - Lowercase
- `{{array | length}}` - Array length
- `{{date | format('2006-01-02')}}` - Format date

---

### CEL Expressions

Used in FILTER, CONDITION, and other logic nodes.

**Examples:**

```cel
// Comparisons
item.price > 100
item.status == "active"
item.quantity >= 5

// String operations
item.name.contains("premium")
item.email.matches(".*@example.com")

// Logical operators
item.price > 100 && item.status == "active"
item.quantity == 0 || item.discontinued == true

// Date comparisons
item.created_at > "2025-01-01"
item.updated_at < now()

// Array operations
item.tags.exists(tag, tag == "featured")
```

---

## Complete Workflow Examples

### Example 1: WhatsApp AI Assistant with Memory

```json
{
  "name": "WhatsApp AI Assistant",
  "description": "AI-powered WhatsApp assistant with conversation memory",
  "trigger": {
    "type": "CHANNEL_WEBHOOK",
    "filters": {
      "channel_ids": ["whatsapp-channel-uuid"]
    }
  },
  "nodes": [
    {
      "id": "get_history",
      "name": "Get Conversation History",
      "type": "AGENT_GET_MESSAGES",
      "config": {
        "session_id": "{{trigger.body.sender_id}}",
        "limit": 20,
        "output_format": "full"
      },
      "on_success": ["ai_agent"]
    },
    {
      "id": "ai_agent",
      "name": "Process with AI",
      "type": "AI_AGENT",
      "config": {
        "provider": "openai",
        "model": "gpt-4",
        "credential_id": "openai-cred-uuid",
        "system_prompt": "You are a helpful customer service assistant.",
        "prompt": "{{trigger.body.text}}",
        "temperature": 0.7,
        "max_tokens": 500,
        "use_memory": true,
        "max_auto_iterations": 3
      },
      "on_success": ["send_response", "add_to_history"]
    },
    {
      "id": "send_response",
      "name": "Send WhatsApp Response",
      "type": "SEND_MESSAGE",
      "config": {
        "channel_id": "{{trigger.body.channel_id}}",
        "recipient_id": "{{trigger.body.sender_id}}",
        "text": "{{nodes.ai_agent.ai_response}}"
      },
      "on_success": ["cleanup_check"]
    },
    {
      "id": "add_to_history",
      "name": "Add Response to History",
      "type": "AGENT_ADD_MESSAGE",
      "config": {
        "session_id": "{{trigger.body.sender_id}}",
        "role": "assistant",
        "content": "{{nodes.ai_agent.ai_response}}"
      },
      "on_success": ["cleanup_check"]
    },
    {
      "id": "cleanup_check",
      "name": "Check Message Count",
      "type": "AGENT_MESSAGE_STATS",
      "config": {
        "session_id": "{{trigger.body.sender_id}}"
      },
      "on_success": ["cleanup_condition"]
    },
    {
      "id": "cleanup_condition",
      "name": "Should Cleanup?",
      "type": "CONDITION",
      "config": {
        "condition_type": "greater_than",
        "field": "nodes.cleanup_check.total_messages",
        "value": 100
      },
      "on_success": ["cleanup_old"],
      "on_failure": []
    },
    {
      "id": "cleanup_old",
      "name": "Cleanup Old Messages",
      "type": "AGENT_DELETE_MESSAGES",
      "config": {
        "session_id": "{{trigger.body.sender_id}}",
        "keep_system_prompt": true
      }
    }
  ]
}
```

---

### Example 2: Scheduled Data Processing with SQL

```json
{
  "name": "Daily User Report",
  "description": "Generate and send daily user activity report",
  "trigger": {
    "type": "SCHEDULE",
    "config": {
      "cron": "0 9 * * MON-FRI",
      "timezone": "America/New_York"
    }
  },
  "nodes": [
    {
      "id": "fetch_users",
      "name": "Fetch Active Users",
      "type": "SQL",
      "config": {
        "database_engine": "postgres",
        "credential_id": "db-cred-uuid",
        "query_type": "select",
        "query": "SELECT * FROM users WHERE status = :status AND last_login > :date",
        "parameters": {
          "status": "active",
          "date": "{{now | subtract_days(1)}}"
        },
        "output_format": "array",
        "max_rows": 1000
      },
      "on_success": ["filter_premium"]
    },
    {
      "id": "filter_premium",
      "name": "Filter Premium Users",
      "type": "FILTER",
      "config": {
        "items": "nodes.fetch_users.rows",
        "condition": "item.plan == 'premium'",
        "output_mode": "matching"
      },
      "on_success": ["loop_users"]
    },
    {
      "id": "loop_users",
      "name": "Process Each User",
      "type": "LOOP",
      "config": {
        "iterate_over": "nodes.filter_premium.filtered_items",
        "item_var": "user",
        "body_node": "send_report"
      }
    },
    {
      "id": "send_report",
      "name": "Send User Report",
      "type": "HTTP",
      "config": {
        "method": "POST",
        "url": "https://api.email-service.com/send",
        "credential_id": "email-cred-uuid",
        "body": {
          "to": "{{user.email}}",
          "subject": "Your Daily Activity Report",
          "body": "Hello {{user.name}}, here is your activity report..."
        }
      }
    }
  ]
}
```

---

### Example 3: File Upload to Cloud Storage

```json
{
  "name": "Process and Store Document",
  "description": "Receive document via webhook, process, and store in cloud",
  "trigger": {
    "type": "WEBHOOK",
    "config": {
      "mode": "async"
    }
  },
  "nodes": [
    {
      "id": "validate_input",
      "name": "Validate Input",
      "type": "VALIDATE",
      "config": {
        "schema": {
          "file_content": "required",
          "file_name": "required,string",
          "user_id": "required"
        },
        "fail_on_error": true
      },
      "on_success": ["transform_data"],
      "on_failure": ["error_response"]
    },
    {
      "id": "transform_data",
      "name": "Transform Data",
      "type": "TRANSFORM",
      "config": {
        "mappings": {
          "storage_path": "documents/{{trigger.body.user_id}}/{{trigger.body.file_name}}",
          "upload_date": "{{now}}",
          "file_size": "{{trigger.body.file_content | length}}"
        }
      },
      "on_success": ["upload_to_gcs"]
    },
    {
      "id": "upload_to_gcs",
      "name": "Upload to Google Cloud Storage",
      "type": "CLOUD_STORAGE",
      "config": {
        "provider": "gcs",
        "credential_id": "gcs-cred-uuid",
        "operation": "upload",
        "bucket_name": "my-documents",
        "file_path": "{{nodes.transform_data.storage_path}}",
        "file_content_base64": "{{trigger.body.file_content}}",
        "content_type": "application/pdf",
        "make_public": false,
        "metadata": {
          "user_id": "{{trigger.body.user_id}}",
          "upload_date": "{{nodes.transform_data.upload_date}}"
        }
      },
      "on_success": ["save_to_db"],
      "on_failure": ["upload_error"]
    },
    {
      "id": "save_to_db",
      "name": "Save File Metadata",
      "type": "SQL",
      "config": {
        "database_engine": "postgres",
        "credential_id": "db-cred-uuid",
        "query_type": "insert",
        "query": "INSERT INTO documents (user_id, file_name, file_url, upload_date) VALUES (:user_id, :file_name, :file_url, :upload_date)",
        "parameters": {
          "user_id": "{{trigger.body.user_id}}",
          "file_name": "{{trigger.body.file_name}}",
          "file_url": "{{nodes.upload_to_gcs.file_url}}",
          "upload_date": "{{nodes.transform_data.upload_date}}"
        },
        "return_last_insert_id": true
      },
      "on_success": ["success_response"]
    },
    {
      "id": "success_response",
      "name": "Success Response",
      "type": "HTTP_RESPONSE",
      "config": {
        "status_code": 200,
        "body": {
          "success": true,
          "file_url": "{{nodes.upload_to_gcs.file_url}}",
          "document_id": "{{nodes.save_to_db.last_insert_id}}"
        }
      }
    },
    {
      "id": "upload_error",
      "name": "Upload Error Handler",
      "type": "ERROR_HANDLER",
      "config": {
        "catch_from": "upload_to_gcs",
        "enable_retry": true,
        "max_retries": 3,
        "retry_delay_ms": 2000,
        "continue_on_error": false
      },
      "on_success": ["save_to_db"],
      "on_failure": ["error_response"]
    },
    {
      "id": "error_response",
      "name": "Error Response",
      "type": "HTTP_RESPONSE",
      "config": {
        "status_code": 500,
        "body": {
          "success": false,
          "error": "{{error.message}}"
        }
      }
    }
  ]
}
```

---

### Example 4: Multi-Channel Customer Support with AI Tools

```json
{
  "name": "AI Customer Support",
  "description": "Multi-channel AI support with tool calling",
  "trigger": {
    "type": "CHANNEL_WEBHOOK",
    "filters": {
      "channel_ids": ["whatsapp-uuid", "telegram-uuid", "webchat-uuid"]
    }
  },
  "nodes": [
    {
      "id": "buffer_messages",
      "name": "Buffer User Messages",
      "type": "BUFFER",
      "config": {
        "buffer_key": "{{trigger.body.channel_id}}_{{trigger.body.sender_id}}",
        "buffer_strategy": "time",
        "time_window_seconds": 5,
        "output_format": "concatenated",
        "separator": "\n"
      },
      "on_success": ["check_buffer"]
    },
    {
      "id": "check_buffer",
      "name": "Check Buffer Status",
      "type": "CONDITION",
      "config": {
        "condition_type": "exists",
        "field": "nodes.buffer_messages.flushed"
      },
      "on_success": ["get_user_data"],
      "on_failure": []
    },
    {
      "id": "get_user_data",
      "name": "Get User Info from DB",
      "type": "SQL",
      "config": {
        "database_engine": "postgres",
        "credential_id": "db-cred-uuid",
        "query_type": "select",
        "query": "SELECT * FROM customers WHERE phone = :phone",
        "parameters": {
          "phone": "{{trigger.body.sender_id}}"
        },
        "output_format": "first"
      },
      "on_success": ["ai_with_tools"]
    },
    {
      "id": "ai_with_tools",
      "name": "AI Agent with Tools",
      "type": "AI_AGENT",
      "config": {
        "provider": "openai",
        "model": "gpt-4",
        "credential_id": "openai-cred-uuid",
        "system_prompt": "You are a customer support agent. You have access to tools to check order status, schedule appointments, and search the knowledge base. Customer info: {{nodes.get_user_data.output}}",
        "prompt": "{{nodes.buffer_messages.buffered_text}}",
        "temperature": 0.7,
        "max_tokens": 500,
        "use_memory": true,
        "max_auto_iterations": 5,
        "tools": [
          "check-order-tool-uuid",
          "schedule-appointment-tool-uuid",
          "kb-search-tool-uuid"
        ]
      },
      "on_success": ["send_response", "update_context"]
    },
    {
      "id": "send_response",
      "name": "Send Response to Channel",
      "type": "SEND_MESSAGE",
      "config": {
        "channel_id": "{{trigger.body.channel_id}}",
        "recipient_id": "{{trigger.body.sender_id}}",
        "text": "{{nodes.ai_with_tools.ai_response}}"
      },
      "on_success": ["log_interaction"]
    },
    {
      "id": "update_context",
      "name": "Update Session Context",
      "type": "AGENT_UPDATE_SESSION_CONTEXT",
      "config": {
        "session_id": "{{trigger.body.sender_id}}",
        "context_updates": {
          "last_interaction": "{{now}}",
          "interaction_count": "{{session.interaction_count | default 0 | add 1}}",
          "resolved": false
        },
        "merge": true
      }
    },
    {
      "id": "log_interaction",
      "name": "Log to Database",
      "type": "SQL",
      "config": {
        "database_engine": "postgres",
        "credential_id": "db-cred-uuid",
        "query_type": "insert",
        "query": "INSERT INTO interactions (customer_id, channel, message, response, timestamp) VALUES (:customer_id, :channel, :message, :response, :timestamp)",
        "parameters": {
          "customer_id": "{{nodes.get_user_data.output.id}}",
          "channel": "{{trigger.body.channel_id}}",
          "message": "{{trigger.body.text}}",
          "response": "{{nodes.ai_with_tools.ai_response}}",
          "timestamp": "{{now}}"
        }
      }
    }
  ]
}
```

---

## Best Practices

### 1. Node Naming

- Use descriptive names: `"Get User Data"` instead of `"Node 1"`
- Use consistent naming patterns
- Use aliases for frequently referenced nodes

### 2. Error Handling

- Always include error handlers for critical operations
- Use retry logic for transient failures
- Provide meaningful error messages
- Use fallback values with default filters

### 3. Context Management

- Keep context clean and organized
- Use `context_updates` for data needed by downstream nodes
- Use `output` for final results
- Clear context when no longer needed

### 4. Performance

- Use parallel execution where possible (`on_success: ["node1", "node2"]`)
- Set appropriate timeouts
- Limit database query results
- Use filters early to reduce data volume

### 5. Security

- Use credentials for sensitive data
- Never hardcode API keys or passwords
- Validate input data
- Use secure credential storage

### 6. Agent Memory

- Clean up old sessions regularly
- Set reasonable message limits
- Use context filters for targeted cleanup
- Keep system prompts when clearing memory

### 7. Testing

- Test with small data sets first
- Use TEST_HTTP channel for development
- Test error scenarios
- Monitor execution times

### 8. Variables and Expressions

- Use explicit paths: `{{trigger.body.user_id}}`
- Use filters for transformations: `{{value | default('N/A')}}`
- Validate data before use
- Use CEL for complex conditions

### 9. Workflow Design

- Keep workflows focused on a single purpose
- Break complex workflows into sub-workflows
- Use meaningful node IDs
- Document complex logic in descriptions

### 10. Monitoring

- Log important decisions and actions
- Track execution metrics
- Monitor error rates
- Set up alerts for critical failures

---

## Appendix: Common Patterns

### Pattern 1: Async Webhook with Validation

```json
{
  "trigger": { "type": "WEBHOOK", "config": { "mode": "async" } },
  "nodes": [
    {
      "id": "validate",
      "type": "VALIDATE",
      "on_success": ["process"],
      "on_failure": ["error"]
    },
    { "id": "process", "type": "...", "on_success": ["notify"] },
    { "id": "notify", "type": "SEND_MESSAGE" },
    { "id": "error", "type": "HTTP_RESPONSE" }
  ]
}
```

### Pattern 2: Retry with Exponential Backoff

```json
{
  "id": "api_call",
  "type": "HTTP",
  "on_failure": ["error_handler"]
},
{
  "id": "error_handler",
  "type": "ERROR_HANDLER",
  "config": {
    "enable_retry": true,
    "max_retries": 3,
    "retry_backoff": true
  }
}
```

### Pattern 3: Conditional Branching

```json
{
  "id": "check_status",
  "type": "CONDITION",
  "on_success": ["handle_active"],
  "on_failure": ["handle_inactive"]
}
```

### Pattern 4: Parallel Processing

```json
{
  "id": "fetch_data",
  "type": "HTTP",
  "on_success": ["process_a", "process_b", "process_c"]
},
{
  "id": "merge_results",
  "type": "MERGE",
  "config": {"sources": ["process_a", "process_b", "process_c"]}
}
```

### Pattern 5: Loop with Transformation

```json
{
  "id": "transform",
  "type": "TRANSFORM",
  "on_success": ["loop"]
},
{
  "id": "loop",
  "type": "LOOP",
  "config": {
    "iterate_over": "nodes.transform.items",
    "body_node": "process_item"
  }
}
```

---

## Quick Reference: Node Types

| Type                         | Category    | Description                        |
| ---------------------------- | ----------- | ---------------------------------- |
| AI_AGENT                     | AI          | Execute AI tasks with LLM models   |
| HTTP                         | Integration | Make HTTP/REST API calls           |
| SEND_MESSAGE                 | Integration | Send messages via channels         |
| TRANSFORM                    | Data        | Map and transform data             |
| FILTER                       | Data        | Filter arrays with conditions      |
| VALIDATE                     | Data        | Validate input data                |
| MERGE                        | Data        | Combine data from multiple sources |
| SET_CONTEXT                  | Data        | Set workflow variables             |
| CONDITION                    | Logic       | Branch based on conditions         |
| SWITCH                       | Logic       | Route based on value               |
| LOOP                         | Logic       | Iterate over collections           |
| ERROR_HANDLER                | Logic       | Handle errors with retry           |
| DELAY                        | Control     | Pause execution                    |
| BUFFER                       | Control     | Buffer messages                    |
| SUB_WORKFLOW                 | Control     | Execute sub-workflows              |
| HTTP_RESPONSE                | Control     | Format HTTP response               |
| AGENT_GET_MESSAGES           | Agent       | Get conversation messages          |
| AGENT_ADD_MESSAGE            | Agent       | Add message to conversation        |
| AGENT_UPDATE_SESSION_CONTEXT | Agent       | Update session context             |
| AGENT_DELETE_MESSAGES        | Agent       | Delete messages                    |
| AGENT_CLEAR_MEMORY           | Agent       | Clear conversation memory          |
| AGENT_MESSAGE_STATS          | Agent       | Get message statistics             |
| AGENT_CLEANUP_SESSIONS       | Agent       | Cleanup old sessions               |
| SQL                          | Database    | Execute SQL queries                |
| CLOUD_STORAGE                | Storage     | Cloud storage operations           |
| FILE_STORAGE                 | Storage     | File storage operations            |
| ACTION                       | Utility     | Execute custom actions             |

---

## Quick Reference: Channel Types

| Type      | Features                                      | Max Message | Max Attachment |
| --------- | --------------------------------------------- | ----------- | -------------- |
| WHATSAPP  | Text, Media, Interactive, Templates, Location | 4096 chars  | 16MB           |
| INSTAGRAM | Text, Media, Interactive, Reactions           | 1000 chars  | 8MB            |
| TELEGRAM  | Text, Media, Buttons, Location, Threads       | 4096 chars  | 50MB           |
| EMAIL     | Text, HTML, Attachments, Templates            | 100K chars  | 25MB           |
| SMS       | Text only                                     | 160 chars   | -              |
| WEBCHAT   | Text, Media, Interactive, Reactions           | 10K chars   | 10MB           |

---
