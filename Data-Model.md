User
- Id
- Roles
  - Admin
  - Volunteer
  - Institution

- Email
- (PasswordHash)
- RegisteredAt
- ValidatedAt


Volunteer : User
- Guid UserId
- string Name
- bool IsActive
- string<5-digits> ZipCode
- string<+491234567890> PrimaryPhoneNumber
- string<+491234567890> SecondaryPhoneNumber
- string<markdown> Bio
- string[] Tags
- Institution[] Institutions

Institution : User
- Guid UserId
- string Name
- string ContactName
- string<5-digits> ZipCode
- string<+491234567890> PrimaryPhoneNumber
- string<+491234567890> SecondaryPhoneNumber
- bool? Vetted
- Volunteer[] Volunteers

Tag
- int Id
- string Name

Experience
- Guid VolunteerId
- int TagId

LinkedVolunteers
- Guid VolunteerId
- Guid InstitutionId

Message
- Guid SenderId
- Guid SubjectId
- enum Type
- string<markdown>