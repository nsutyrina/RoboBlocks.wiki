## Purpose
Detail the structure of the Firestore database used in the app.

## Database Diagram
Visual representation of the collections and documents.
```
+-------------------+                     +-------------------+
|   Collection:     |                     |   Collection:     |
|      users        |                     |  nps_feedback     |
+-------------------+                     +-------------------+
| - email           | <String>            | - feedbackText    | <String>
| - display_name    | <String>            | - timestamp       | <DateTime>
| - photo_url       | <Image Path>        | - score           | <String>
| - uid             | <String>            | 
| - created_time    | <DateTime>          |    
| - phone_number    | <String>            |    
| - age             | <Integer>           | 
| - LastLogin       | <DateTime>          |
| - loginStreak     | <Integer>           |    
+-------------------+                     +-------------------+
```
## Collections and Documents
Description of each collection and the structure of its documents.

### users 
- Purpose: This collection contains the documents that represent the user information for their account. Each document represents a single user.
- Document ID: This is the uid generated automatically to represent this document.
- Document structure: Each document in the Users collection represents an individual user and contains fields that describe their profile and interactions in the app. A user document is structured as follows:

```
{
"created_time": "May 3, 2025 at 8:39:43 PM UTC-4",
"display_name": "User Name", 
"email": "user@example.com",  
"photo_url": "path/to/image.jpg", 
"uid": "unique-user-id", 
"phone_number": "+1234567890",
"age": 15,  
"LastLogin": "May 3, 2025 at 8:30:00 PM UTC-4",
"loginStreak": 7
}
```

### nps_feedback
- Purpose: This collection is used to store feedback provided by users regarding their experience with the RoboBlocks app.
- Document ID: This is the uid generated automatically to represent this document.
- Document structure: Each document in the nps_feedback collection represents a user response and includes the following fields:

```
{
"feedbackText": "I would recommend this app",
"timestamp": "May 3, 2025 at 8:39:43 PM UTC-4", 
"score": "5",
}
```

## Fields and Data Types
Details of the fields within each document, including data types and any relationships between collections.

### users
- **email (String):** The email address of the user.  
- **display_name (String):** The display name or nickname of the user.  
- **photo_url (Image Path):** The path or URL to the user's profile picture.  
- **uid (String):** A unique identifier for the user.  
- **created_time (DateTime):** The timestamp indicating when the user account was created.  
- **phone_number (String):** The user's phone number.  
- **age (Integer):** The user's age.  
- **LastLogin (DateTime):** The timestamp of the user's most recent login.  
- **loginStreak (Integer):** The number of consecutive days the user has logged in.

#### nps_feedback
- **feedbackText (String):** The text of the feedback provided by the user.  
- **timestamp (DateTime):** The timestamp when the feedback was submitted.  
- **score (String):** The NPS score given by the user, typically represented as a string (e.g., "10").  

## JSON Schema
This section displays the JSON schema of the documents within the Firestore following the 305Soft standard JSON schema format.

### users

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "User",
  "description": "Schema for user documents in Firestore",
  "type": "object",
  "properties": {
    "email": {
      "description": "The email address of the user",
      "type": "string",
      "format": "email"
    },
    "display_name": {
      "description": "The display name of the user",
      "type": "string"
    },
    "photo_url": {
      "description": "The URL of the profile photo of the user",
      "type": "string",
      "format": "uri"
    },
    "uid": {
      "description": "The unique identifier for the user",
      "type": "string"
    },
    "created_time": {
      "description": "The time when the user was created",
      "type": "string",
      "format": "date-time"
    },
    "phone_number": {
      "description": "The phone number of the user",
      "type": "string",
      "pattern": "^\\+?[1-9]\\d{1,14}$"
    },
    "age": {
      "description": "The age of the user",
      "type": "integer",
      "minimum": 0
    },
    "LastLogin": {
      "description": "The last login time of the user",
      "type": "string",
      "format": "date-time"
    },
    "loginStreak": {
      "description": "The current login streak of the user",
      "type": "integer",
      "minimum": 0
    }
  },
  "required": ["email", "display_name", "uid", "created_time"]
}
```

### nps_feedback

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "NPS Feedback",
  "description": "Schema for NPS feedback documents in Firestore",
  "type": "object",
  "properties": {
    "feedbackText": {
      "description": "The text of the feedback provided by the user",
      "type": "string"
    },
    "timestamp": {
      "description": "The time when the feedback was submitted",
      "type": "string",
      "format": "date-time"
    },
    "score": {
      "description": "The NPS score provided by the user (typically a string representation of a number, e.g., '10')",
      "type": "string"
    }
  },
  "required": ["feedbackText", "timestamp", "score"]
}
```