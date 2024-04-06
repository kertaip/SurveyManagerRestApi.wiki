# Welcome to the SurveyManagerRestApi wiki!

This is a service to manage surveys using REST APIs.
See authentication and API list below:

## Authentication:
username: admin<br>
password: password

## API list

* GET retrieve all surveys: /surveys/
* GET retrieve  specific survey: /surveys/{surveyId}
* GET retrieve  all questions: /surveys/{surveyId}/questions
* GET retrieve  specific question: /surveys/{surveyId}/questions/{questionId}

* POST add new survey question: /surveys/{surveyId}/questions
* PUT update specific questions: /surveys/{surveyId}/questions/{questionId}

* DELETE delete specific questions: /surveys/{surveyId}/questions/{questionId}

POST and PUT calls requires a Question object in the payload
Structure of the Question object:<br>
{<br>
"description": "Most Popular Cloud Platform Today",<br>
"options":["AWS", "Azure", "Google Cloud", "Oracle Cloud"],<br>
"correctAnswer": "AWS"<br>
}