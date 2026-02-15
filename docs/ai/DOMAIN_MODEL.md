# Domain Model

Board
- id
- name
- owner

List
- id
- boardId
- name
- position

Task
- id
- title
- description
- status
- assignee
- labels
- aiEligible (boolean)

Comment
- id
- taskId
- author
- content

AuditLog
- entity
- action
- actor
- timestamp
