# 1. Roles

**Administrator** 

[DONE] Administrator is a superuser with full rights of managing the platform

**User**

[DONE] Regular user of the platform

**Research supervisor**

[DONE] User of the platform who has initiated a research (research supervisor role of a user applies to a particular research only)

**Researcher**

[DONE] User of a platform who participates in research (researcher role of a user applies to a particular research only)

# 2. User Stories

### 2.1. Register

#### Story
As a User I need to register so that I can use the platform

#### Applicable roles: 
_User_

#### Acceptance criteria

1. [DONE] The system requires email to register
2. [DONE] The system requires name of the user
3. [DONE]The system allows user to add description. The description should support HTML tags.
4. The system sends confirmation email for registration
5. [DONE] After the registration the User can use all functionality of the platform

### 2.2. Log in Log out
[DONE] Obvious thing

### 2.2.1. Forget password

#### Story
As a User I need be able to renew passwork in case I forgot it.

#### Applicable roles: 
_User_

#### Acceptance criteria

1. The system requires email to renew the password:
```
Sender: Szkocka research group
Title: Reset password instructions
Body: 
"Hello [email],
Someone has requested a link to change your password. You can do this through the link below.
[Link to password reset page with the text "Change your password"]

If you didn’t request this, please ignore this email. Your password won’t change until you access the link above and create a new one."
```
2. The system sends password reset link to the email
3. Password reset link expires in 24 hours after being sent
4. Password reset page requires the user to set up and confirm new password
5. After the password is changed, password reset page should not be accessible by the old url

### 2.3. Edit About page

#### Story

As an Administrator I need to edit About page so that I can keep the community informed about vision, goals and rules of the research group

#### Applicable roles: 
_Administrator_

#### Acceptance criteria
1. [DONE]The system supports HTML tags in the About page

### 2.4. Add news

#### Story

As an Administrator I need to add news so that I can keep the community informed about updates of the research group

#### Applicable roles: 
_Administrator_

#### Acceptance criteria

1. [DONE]The system requires title and body for the news
2. [DONE]The system supports HTML tags in the news body
3. [DONE]The system shows news on the News page in chronological order

### 2.4.1 Ban/delete users

#### Story

As an Administrator I need to ban and delete users to prevent fraud and manage user base

#### Applicable roles: 
_Administrator_

#### Acceptance criteria

1. Banned user cannot log in to the platform
2. The system informs the user that she were banned and suggest contacting administrator by email for details
3. The administrator should be able to decide if all researches, comments and profile of the banned user should be deleted or not (just two options: delete all or delete nothing).
4. Banned user is not removed from the user database
5. Deleted user should be removed from user database
6. The administrator should be able to decide if all researches, comments and profile of the deleted user should be deleted or not (just two options: delete all or delete nothing).

### 2.4.2 Administer research

#### Story

As an Administrator I need to administer researches to prevent fraud and spam

#### Applicable roles: 
_Administrator_

#### Acceptance criteria

1. [DONE]The system allows administrators to change name, description and image of the research at any time
2. The system shows administrators all forums and posts of all researches
3. [DONE]The system allows administrators to rename any forum
4. [DONE]The system allows administrators to edit any post
5. [DONE]The system allows administrators to delete any research
6. [DONE]The system allows administrators to delete any forum
7. [DONE]The system allows administrators to delete any post
8. The system shows administrators all Researchers of the research and Research Supervisor
9. The system allows administrators to add or remove any Researcher from research
10. The system allows administrators to change Research Supervisor of the research

### 2.5. Create research

#### Story

As a User I need to create Research so that I can start getting the team together and working on the research idea

#### Applicable roles: 
_User_

#### Acceptance criteria

1. [DONE] The system requires Research name, research area and tags to be provided
2. [DONE] The system requires short description of the Research
3. [DONE] The system requires detailed Research description
4. [DONE]The system allows HTML links in Research descriptions (both)
5. [DONE] After the Research is created the system adds it to the lst of researches in the selected research area
6. [DONE] The user who has created the Research takes role of Research supervisor for this research
7. [DONE] The system creates an empty forum for Research
8. [DONE] Research forum should support HTML tags and LaTeX notation
9. [DONE] Only Research supervisor and Researches of this research can see the research forum
10. [DONE] Administrators of the systems are administrators of all research forums. Research supervisors cannot administer forums
11. The system sends email notifications to every Researcher who participates in research about every new posts in the research forums. The system does not notify the researchers about their own posts. The email format is the following:
```
  Sender: Szkocka research group
  Title: Szkocka: "[name of the research]" update: new post in "[thread name]"
  Body: “Dear [Name of researcher],

[name of the researcher who posted the post] has posted a post in "[thread name]":

"[Post text]"

Answer on Szkocka:
[Link to the thread]

This email has been sent by Szkocka research group email robot
Szkocka research group
```
12. Researchers and research supervisors can edit and delete their comments. They should not be able to delete forum the threads.

### 2.6. Invite researches

#### Story

As a Research supervisor I need to invite researchers to join my research so that I can create my research team

#### Applicable roles: 
_Research supervisor_

#### Acceptance criteria

1. [DONE] The system requires email of the researcher to be invited
2. [DONE] The system requires name of the researches to be invited
3. [DONE] The system allows Research supervisor to add custom text to research invitation
4. [DONE] The system forms email as following:
```
  Sender: Szkocka research group
  Title: [Name of Research supervisor] invites you to join “[name of the research]” research
  Body: “Dear [Name of researcher],

[Name of Research supervisor] invites you to join “[name of the research]” research.

[Custom text provided by Research supervisor]

[Detailed research description]

[Link to join the research with text “Join the research”]

This email has been sent by Szkocka research group email robot
Szkocka research group
```

### 2.7. Change research status

#### Story

As a Research supervisor I need to change the research status so that I can manage completed and on-hold researches

#### Applicable roles: 
_Research supervisor_

#### Acceptance criteria

1. [DONE]The system allows Research supervisor to change status of any of her researches to one of the following: Active, Closed, On-hold.
2. [DONE]Researchers and Research supervisor should be able to participate in forums of researches of any status (either Active, or Closed or On-hold).


### 2.8. Manage research

#### Story

As a Research supervisor I need to manage the research so that I can keep it up to date

#### Applicable roles: 
_Research supervisor_

#### Acceptance criteria

1. [DONE]The system allows Research supervisor to change name, short and long description of the Research
2. [DONE]The system allows Research supervisor to delete (“kick”) Researchers from the Research

### 2.9. Browse researches

#### Story

As a site visitor I need to browse researched to decide if I want to join the community

#### Applicable roles: 
_All_

#### Acceptance criteria

1. [DONE] The system allows selecting researches by tags
2. [DONE] The system shows by default active researches only. The guest can switch showing all researches
3. [DONE] The system supports search of researches by keywords
4. [DONE] The system shows tagcloud of all researches
5. [DONE] The system shows researches as a list of names and short descriptions

### 2.10. Join the Research

#### Story

As a User I need to join researches so that I can participate in research activities

#### Applicable roles: 
_Users_

#### Acceptance criteria

1. [DONE]The system allows a User to join any Research
2. [DONE] The system sends Join research request to Research supervisor
2.1. The system forms email as following:
```
  Sender: Szkocka research group
  Title: [Name of researcher] wants to join “[name of the research]” research
  Body: “Dear [Name of research supervisor],

[Name of researcher] wants to join “[name of the research]” research.

Please approve or reject this request by following the link:
[Link to join the research]

This email has been sent by Szkocka research group email robot
Szkocka research group
```
3. [DONE] After the Research supervisor approves the request the User takes role of Researcher in this research and can access research forum
4. [DONE] The research information indicates whether the user sent join request to it

### 2.11. Change my profile information

#### Story

As a user, I need to communicate my skills and background to the others so that they can understand better if they want to work with me

#### Applicable roles
User

#### Acceptance criteria
1. [DONE]The system allows user to write information about herself in About field on a user profile. About field should support HTML tags.