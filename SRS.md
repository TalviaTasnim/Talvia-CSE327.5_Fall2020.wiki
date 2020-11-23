
# Software Requirements Specification 
# for Universal Speech/Text Converter (US/TC)

***



## **Prepared By**

Talvia Tasnim Prante - 1711206042

Safayat Reza Anan – 1711491042

Rubaida Ferdous - 1711126042

Md. Azizul Hossain - 1712686042



***

### North South University


### CSE327- Software Engineering


### Fall 2020


***

## 1.1 Purpose
The purpose of this project is to create an application that can scan any written document and also extract text from still pictures, detect the language, translate it to English, and converts the text to any dedicated language. This SRS describes the whole system of our software. It will help the people who travel to different countries either for seeking a job or for vacation. Assuming that it is difficult and time-consuming to learn a different language, we want to develop an app that will help these people to navigate through an unknown country. This SRS describes the whole system of our software.

## 1.2 Intended Audience

•	People who travel to different countries for vacation purposes.

•	People who travel to different countries for working purposes.

•	People who want to learn a new language with or without any academic help. 

•	People who work in international online platforms and need to interact with different lingual people. 

•	Geographic audience: National and International.


## 1.3 Intended Use:

This project is a prototype for the Universal Speech/Text Converter (US/TC) with Optical Character Recognition (OCR) and it is not restricted to a certain premise. This has been implemented under the guidance of a university professor. This project is useful for any age of users.

## 1.4 Product Scope

The software system being produced is called the Universal Speech/Text. It is being produced for a user interested in different languages. This system/software is designed to provide automation support for the people. This system is largely cross-platform and is available to anyone using the Internet. This system will be run on a central server with each user having a remote user interface through an app to interact with it.
US/TC will allow any user to use this app even without creating an account. This system will allow users to read texts from any image containing texts, language identification of the texts, translate the texts to any language. This will also translate text to speeches and vice-versa. This system will have features like grammar and spell checker of the translated text. One of the important features will be storing the history of the users so the user does not have to write/input the same word/sentences again for translation. 

## 1.5 Risk Definitions

The main risk is to translate language from one language to another without changing the syntax and the semantics. There are some possibilities of inappropriate pronunciation and change of local tone. Also, this project might take an additional couple of weeks to be finished.

## 1.6 References

•	http://www.dropitproject.com/assets/guides/DropIt_SRS.pdf

•	https://ieeexplore.ieee.org/document/278253

 ## 2.1 User Classes and Characteristics

 A typical user should have some experience using web applications and mobile operating systems.  Users most frequently use the device for language translation and sign interpretation purposes. The customers are not expected to have a high educational and proficiency level or technical expertise. Hence, user interfaces will be available in popular international languages such as English, French, Hindi, etc.

## 2.2 User Needs:

Here are some of the user needs for the project-

Users want it to be possible to translate any language to their preferred language so that when they see some unknown language for example in a product they can translate it and understand the total meaning. Certain users also want to read the text out loud to them. One section of users wants it to be able to catch what they are saying in any language and transfer it to their preferred language in a readable form. It is a common problem users face when they go to different parts of the world for travel. That is why we are making this in such a way that it can universally recognize any language and translate it and vice versa.



## 2.3 Operating Environment

The operating environment for the project (US/TC) is as listed below-

For Android:

Operating System: Android 7.0

Disk Space: 100 MB

RAM: 1 GB

## 2.4 Constraints

There are some constraints or disadvantages in the case of using an US/TC. Such as –

•	The allowed two months can sometimes be a little short to complete the project

•	As it will have done in Java, so little prior knowledge of the language is a barrier in some cases.

•	Due to the chance of canceling the project anytime if a project mate leaves it becomes difficult to complete the project for the rest of the members.

•	If the original document is of poor quality or the handwriting difficult to read, more mistakes will occur.

## 2.5 Assumptions

**Assumptions are listed below:**

1.	Users travel to different countries for working purposes or vacations.
2.	Users know android applications and how it works.
3.	Users know how to take a picture using a smartphone.
4.	Users know why and how to give an app permission to access the phone’s storage.
5.	Users are from different countries and speak different languages.

**Assumptions that might turn out to be false:**

1.	Users do not know the language of the country they are visiting.
2.	Users are reluctant to learn different languages. 





## 3.1 Functional Requirements

## Feature #1 Text extraction

**Card**- 
As a user, I want to extract text from any image containing text,
So that I can read the text from my phone.

**Confirmation**

**Acceptance Criterion 1 (Success):**

Given that the user allowed permission to access the phone’s camera When the user requests to extract text from any image.
Then ensure the text is extracted and displayed on the phone’s display. 

**Acceptance Criterion 2 (Success)**:
Given that the user allowed permission to access the phone’s storage
When the user requests to extract text from any image
Then ensure the image is acquired from the phone’s storage and text is extracted and displayed.

**Acceptance Criterion 3 (Failure):**
Given that there is no text to be extracted
When the user requests to extract text from any image
Then ensure the “no text found” message is displayed.

## Feature #2 Text language identification


**Card**-
As a user, I want to identify the language of the text. So that I can know which language the text belongs to.

**Confirmation**

**Acceptance Criterion 1 (Success)**:

Given that the text is successfully extracted. When the user wants to identify the language of the text. Then ensure the language is identified properly.

**Acceptance Criterion 2 (Success)**:

Given that the extracted text contains numbers and symbols. When the user wants to identify the language of the text. Then ensure the language is identified properly for them text-only.

**Acceptance Criterion 3 (Failure)**:

Given that the extracted text only contains numbers and symbols. When the user wants to identify the language of the text. Then ensure the “No text to identify language” message is displayed.

## Feature #3 Text translation

**Card**- 
As a user, I need to be able to translate any text into my native language. So that I know the meaning of the text.

**Confirmation**
	
**Acceptance Criterion 1 (Success):**

Given that the text is extracted successfully. When the user wants to translate any text. Then ensure the text is translated correctly.

**Acceptance Criterion 2 (Failure):**

Given that the text is not extracted successfully. When the user wants to translate any text. Then ensure the “No text found!” message is displayed.

**Acceptance Criterion 3 (Failure):**

Given that the extracted text only contains numbers and symbols. When the user wants to translate any text. Then ensure the “No text found!” message is displayed.

## Feature #4 Grammar and spell-checker

**Card**- 
As a user, I need to be able to check the grammar and spelling of the translated text. So that I know the translated text is grammatically correct.

**Confirmation**

**Acceptance Criterion 1 (Success)**:

Given that the text is translated correctly. When the user wants to check the grammar and spelling. Then ensure the text is grammatically correct.


**Acceptance Criterion 2 (Failure)**:

Given that the text is grammatically incorrect. When the user wants to check the grammar and spelling. Then ensure to suggest a grammatically correct form of the text.

## Feature #5 Save the original(extracted) and translated text


**Card**- 
As a user, I need to be able to save both original(extracted) and translated text. So that I can use them for future reference.

**Confirmation**

**Acceptance Criterion 1 (Success)**:

Given that the text is extracted, translated and the user permitted to access the phone’s storage. When the user wants to save the original(extracted) and translated text. Then ensure that both texts are saved as a “.txt” document.

**Acceptance Criterion 2 (Failure)**:

Given that no text is extracted, translated and the user did not permit to access the phone’s storage. When the user wants to save the original(extracted) and translated text. Then ensure the “Nothing to save” message is displayed.

## Feature #6 Text to Speech (TTS)	


**Card**- 

As a user, I need to be able to convert any text to speech. So that I can converse with foreign people.

**Confirmation**

**Acceptance Criterion 1 (Success)**:

Given that a text is given as an input. When the user wants to convert any text to speech. Then ensure the text is converted from text to speech for the desired language.

**Acceptance Criterion 2 (Failure)**:

Given that no text is given as an input. When the user wants to convert any text to speech. Then ensure the “No text found!” message is displayed.

## Feature #7 Speech to Text (STT)


**Card**- 
As a user, I need to be able to convert any speech to text. So that I can converse with foreign people.

**Confirmation**

**Acceptance Criterion 1 (Success)**:

Given that a speech is given as an input. When the user wants to convert any speech to text. Then ensure the speech is converted from speech to text for the desired language.

**Acceptance Criterion 2 (Failure)**:

Given that no speech is given as an input. When the user wants to convert any speech to text. Then ensure the “Please say something?” message is displayed.

## Feature #8 Multi-language support


**Card**- 
As a user, I need to be able to use the application in any language. So that I can use the application in my native tongue.

**Confirmation**

**Acceptance Criterion 1 (Success)**:

Given that the application supports a language. When the user wants to use the application in any language. Then ensure every button and text is converted to that particular language.

**Acceptance Criterion 2 (Failure)**:

Given that the application does not support a language. When the user wants to use the application in any language. Then ensure the “Language not supported” message is displayed.

## 3.2 Nonfunctional Requirements:

**Performance**

1.	The application must extract text from an image within a second.
2.	Language detection of the extracted text must be fast.
3.	Translation of the extracted text must depend on the user.
4.	Text to Speech (TTS) conversion must be fast.
5.	Speech to Text (STT) conversion must be fast.

**Safety**

1.	The application is safe to use for all ages.

**Security**

1.	The application will not require any user’s personal information and the user’s location.
2.	The application must ask permission to access the user’s camera and storage.
3.	The application will not store any data without the user’s permission.
4.	The application will not upload any data on the internet.

**Quality**

1.	The application must provide accurate extraction of the texts, numbers, and symbols.
2.	Language identification of the texts must be accurate.
3.	Converted text’s grammar will be correct.
4.	Speech to text conversion will be accurate.
5.	Text to speech conversion will be accurate.
6.	The application will be user friendly.
