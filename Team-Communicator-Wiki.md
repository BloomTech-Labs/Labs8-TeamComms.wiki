[Imgur](https://i.imgur.com/yjskeji.png)


## A web app that helps distributed or remote teams communicate questions and stay in sync.

### PROBLEM: 
Educational content is lost from zoom during remote calls that could be saved and reused. What if we could transcribe and save all student/attendee questions during online lectures/brown bags? 

### SOLUTION:
Our goal is to create an app that works in sync with Zoom calls to fix an internal problem at Lambda School - Content is lost from Zoom calls that could be saved and reused from each cohort. What if we could transcribe and save all student questions during lecture and brown bags? Our goal is to give back to Lambda with our labs project by creating an app that takes content creation to a whole new level. Questions are no longer lost during lecture - each question is timestamped (when answered) for transcription. Instructors can choose to answer or punt questions. The major feature of our app is recording and pushing zoom calls directly to Youtube, transcribing the calls and pushing transcribed information to a GitHub Wiki page (in this case, it would be a test repo until permissions were granted to update the Lambda School wiki). This allows every lambda lecture to be searchable based on transcription results, editable by students and open source for all cohorts to come. 

The app could also be repurposed for other remote professional or educational teams whose business would benefit from additional education-related content creation.

Setup: Yarn, ESLint, Prettier, Airbnb

Day 1 - Research
Tristan 
-Youtube API

Jameson 
-Zoom API

Austin 
-Twilio API, Swipe

JJ 
-Socket.io

All
-Research github workflow (everyone)
-Research airbnb style guide



### Front-End
Netlify
React
Redux-Saga
Styled-Components


### Backend
Heroku
Knex
Argon2 (instead of bcrypt) or ?
Node/Express
Postgres


###API's
Zoom API
Swipe

## Features:
Questions portion
Complete or not complete a question, with timestamp when completed

### Notifications
Twilio - send sms
-https://www.twilio.com/blog/send-an-sms-react-twilio
SendGrid -send e-mails
-https://sendgrid.com/solutions/email-api

### Real time chat
-Socket.io

~~Amazon Transcribe~~
~~https://aws.amazon.com/transcribe/faqs/~~
~~S3 bucket test zoom transcribe file (JJAshcraft) https://s3.amazonaws.com/test-bucket-team-communicator/audio_only.m4a~~
~~Hosting Videos/Audio Recording on AWS~~
After Initial testing with an s3 bucket and test transcription file, we have determined that Amazon Transcribe is not a viable option. Although it provides great timestamping and fuzzy search capabilities, the cost of the service outweighs the benefit.

### Youtube API auto-uploading video
-Push the questions to the description
-Results return when the video is done processing
Youtube API with Captions (Auto Generated)
-(Run through Google Speech-to-Text if captions don’t work)
-Fuzzy Searching and transcription 

### Push to Github Wiki

### Tentative
Status indicator, ie 15 minutes of inactivity of computer
Push chat, with email + sms notifications
File Uploading
Slack api
Time-clock / attendance tracking  