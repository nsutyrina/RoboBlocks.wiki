## Purpose
Detail the structure of the Firestore database used in the app.

## Database Diagram
Visual representation of the collections and documents.

## Collections and Documents
Description of each collection and the structure of its documents.

### users 
- Purpose: This collection contains the documents that represent the user information for their account. Each document represents a single user.
- Document ID: This is the uid generated automatically to represent this document.
- Document structure: Each document in the Users collection represents an individual user and contains fields that describe their profile and interactions in the app. A user document is structured as follows:
`{

  "created_time": "May 3, 2025 at 8:39:43 PM UTC-4",  

  "display_name": "User Name", 

  "email": "user@example.com",  
  "photo_url": "path/to/image.jpg", 
  "uid": "unique-user-id", 
  "phone_number": "+1234567890",
  "age": 25,  
  "LastLogin": "May 3, 2025 at 8:30:00 PM UTC-4",
  "loginStreak": 7
}`

### nps_feedback
- Purpose: This collection contains the documents that represent the Net Promoter Score (NPS) feedback from each user. Each document represents a single feedback.
- Document ID: This is the uid generated automatically to represent this document.
- Document structure: Each document in the nps_feedback collection represents a response users provide and contains fields as follows:

## Fields and Data Types
Details of the fields within each document, including data types and any relationships between collections.

## JSON Schema
305Soft standard JSON schema