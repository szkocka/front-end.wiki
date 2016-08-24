# Back-end API description

## About service:

### Get information about the platform, which keeps the community informed about vision, goals and rules of the research group
Method: GET <br>
API_URL + pages/about <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {"content": String}`
<br>

### Update information about the platform (requires 'admin' role)
Method: POST <br>
Params: {"content": String} <br>
API_URL + pages/about 
<br>

## Researches service:

### Get research's tags
Method: GET<br>
API_URL + researches/tags <br>
Responses:<br>
`400: {"message": ''}`<br>
`200: {"tags": []}`
<br>

### Create new research
Method: POST <br>
Params: {"title": String, "tags": [], "image_url": String, "area": String, "description": {"brief": String, "detailed": String}} <br>
API_URL + researches 
<br>

### Edit existing research
Method: PUT <br>
Params: {"title": String, "description": {"brief": String, "detailed": String}} <br>
API_URL + researches/{researchId}
<br>

### Search researches by following criterias: tag, keyword, status (active or all), page. "Page" - increment after each editional portion of researches was loaded. All params are optional.
Method: GET<br>
API_URL + queries/researches?keyword={keyword}&status={active or ""}&tag={tag}&page={page} <br>
Responses:<br>
`400: {"message": ''}`<br>
`200: {"researches": [{"status": "", "description": {"detailed": "", "brief": ""}, "area": "", "title": "", "created": "date", "image_url": "url", "relationship_type": "NONE", "id": "", "tags": []}], "supervisor": {"status": "", "supervisor_in": 2, "created_forums": 3, "researcher_in": 0, "posted_messages": 1, "id": "", "email": "", "name": ""}, "researchers": [{"status": "", "supervisor_in": 0, "created_forums": 0, "researcher_in": 1, "posted_messages": 0, "id": "", "email": "", "name": ""}]}`
<br>

### Get research by ID
Method: GET<br>
API_URL + researches/{researchId} <br>
Responses:<br>
`400: {"message": ''}`<br>
`200: {"status": "", "supervisor": {"status": "", "supervisor_in": 2, "created_forums": 3, "researcher_in": 0, "posted_messages": 1, "id": "", "email": "", "name": ""}, "description": {"detailed": "", "brief": ""}, "area": "", "title": "", "created": "", "image_url": "", "researchers": [{"status": "", "supervisor_in": 0, "created_forums": 0, "researcher_in": 1, "posted_messages": 0, "id": "", "email": "", "name": ""}], "relationship_type": "NONE", "id": "", "tags": []}`
<br>

### Research supervisor is able to invite researchers to join his research so that he can create his research team (for research supervisor only)
Method: POST<br>
Params: {"name": String, "email": String, "text": String}
API_URL + researches/{researchId}/invites <br>
Responses:<br>
`400: {"message": "This person was already invited"}`<br>
<br>

### User is able to join researches so that he can participate in research activities
Method: POST<br>
Params: {"researchId": id, "text": String} <br>
API_URL + researches/{researchId}/requests <br>
Responses:<br>
`400: {"message": ""}`<br>
<br>

### Get all "Join" requests for current Research from other Users (for research supervisor only)
Method: GET<br>
API_URL + researches/{researchId}/requests <br>
Responses:<br>
`400: {"message": ""}`<br>
<br>

### Research supervisor is able to accept Join request (for research supervisor only)
Method: POST<br>
Params: {} <br>
API_URL + researches/{researchId}/researchers/{userId}/approved'; <br>
Responses:<br>
`400: {"message": ""}`
<br>

### Research supervisor is able to decline Join request (for research supervisor only)
Method: POST<br>
Params: {} <br>
API_URL + researches/{researchId}/researchers/{userId}/rejected'; <br>
Responses:<br>
`400: {"message": ""}`
<br>

### Research supervisor is able to remove researcher from his Research (for research supervisor only)
Method: DELETE<br>
API_URL + researches/{researchId}/researchers/{userId}'; <br>
Responses:<br>
`400: {"message": ""}`
<br>

## Forum service:

### Get portion of forums. Has optional param "cursor" (for current Research team only)
Method: GET <br>
API_URL + researches/{researchId}/forums?cursor={cursor} <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {"cursor": String, "forums": [{"created": Date, "id": Number, "createdBy": {"name": String}, "subject": String}]}`
<br>

### Get forum by ID (for current Research team only)
Method: GET <br>
API_URL + forums/{forumId} <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {"created": Date, "id": Number, "createdBy": {"name": String}, "subject": String}`
<br>

### Create new forum (for current Research team only)
Method: POST <br>
Params: {"subject": String} <br>
API_URL + researches/{researchId}/forums
<br>

## Messages service:

### Get portion of messages related to current forum. Has optional param "cursor" (for current Research team only)
Method: GET <br>
API_URL + forums/{forumId}/messages?cursor={cursor} <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {"cursor": String, "messages": [{"created": Date, "id": Number, "createdBy": {"name": String}, "message": String}]}`
<br>

### Post new message (for current Research team only)
Method: POST <br>
Params: {"message": String} <br>
API_URL + forums/{forumId}/messages
<br>

## News service:

### Get portion of news. Has optional param "cursor".
Method: GET <br>
API_URL + news?cursor={cursor} <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {"cursor": String, "news": [{"title": String, "image_url": String, "createdBy": [{"name": String}], "created": String, "body": String }]}`
<br>

### Create news (requires 'admin' role)
Method: POST <br>
Params: {"title": String, "body": String, "image_url": String} <br>
API_URL + news 
<br>

## User service:

### Get all (portion of) users. Has optional param "cursor".
Method: GET <br>
API_URL + users?cursor={cursor} <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {"users": []}`
<br>

### Get User's profile by Id.
Method: GET <br>
API_URL + users/{userId} <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {"status": string, "supervisor_in": Number, "created_forums": Number, "researcher_in": [{"status": String, "description": {"detailed": string, "brief": String}, "area": String, "title": String, "created": String, "image_url": String, "relationship_type": "NONE", "id": Number, "tags": []}], "posted_messages": Number, "id": Number, "cv": String, "supervisor_of": [{"status": String, "description": {"detailed": string, "brief": String}, "area": String, "title": String, "created": String, "image_url": String, "relationship_type": "NONE", "id": Number, "tags": []}], "email": string, "name": String}`
<br>

### Get MY profile.
Method: GET <br>
API_URL + users/me <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {}`
<br>

### Update User's profile (requires "admin" role)
Method: PUT <br>
Params: {"cv": String, "name": String} <br>
API_URL + users/{userId}
<br>

### Update My profile (for current user only)
Method: PUT <br>
Params: {"cv": String, "name": String} <br>
API_URL + users
<br>

### Get User's invitations to join other Researches.
Method: GET <br>
API_URL + users/me/invites/researches <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {"researches": ["id": Number, "title": String]}`
<br>

### Accept invitation to join research (for current user only)
Method: POST <br>
Params: {} <br>
API_URL + users/me/invites/researches/{researchId}/accepted
<br>

### Decline invitation to join research (for current user only)
Method: POST <br>
Params: {} <br>
API_URL + users/me/invites/researches/{researchId}/declined
<br>

### Change password (for current user only)
Method: POST <br>
Params: {"oldPassword": String,  "newPassword": String} <br>
API_URL + users/me/password
<br>

### Get Researches created by current User (requires "admin" role)
Method: GET <br>
API_URL + users/{userId}/researches <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {}`
<br>

### Get Forums created by current User (requires "admin" role)
Method: GET <br>
API_URL + users/{userId}/forums<br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {}`
<br>

### Get Messages created by current User (requires "admin" role)
Method: GET <br>
API_URL + users/{userId}/messages <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {}`
<br>

### Delete Users (requires "admin" role)
Method: POST <br>
Params: {"users_ids": Array} <br>
API_URL + users/deleted <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {}`
<br>

### Bann Users (requires "admin" role)
Method: POST <br>
Params: {"users_ids": Array, "ban_forums": Boolean, "ban_messages": Boolean} <br>
API_URL + users/banned <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {}`
<br>