Core-Data-Entity-Documentation
School (this instance is only responsible for caching all schools returned from the global-school-server, so that the user can select his school, if he's open the app for the first time)
apiURL:				the base api url of that school's app-server
country:				the country where the school is located
gtcURL:				the url to the general terms and conditions page
loginMessage: 			the message which the user can read if the viewController for the school-login appears on screen
logo:					binary data of school's logo image
modifiedDate:			date when that school was last updated
name:					simply the school's name
serverID:				the unique ID, the server gave that school
state:					the state where the school is located
street:					the street or address where the school is located (example: "Viersener Straße 209")
wordpressApiURL:		the base url of the wordpress API on the school's website
zipCode: 				zip code where the school is located
city: 					the city where the school is located (for example "Mönchengladbach")
schoolWebsiteURL:		the url of the school website
abbreviation:			short form of the school's name like "BMS",
appServerVersion: 		a string that contains the server-version-number of the school's owned local app-server (so that the application can ensure it is sending the right messages to the right server -> for example if the application's version is newer than the server-version)
schoolType:				a unified string that indicates the school type (for example "Gymnasium")
----- Relationships-----
user: 					the one user (is not nil, if the current user visits that particular school)


User 
this instance is the starting point for all data saved in the database, which specifically depends on the User himself - it is completely independent from the global-school-server part (cached in the "School"-Instance)
when that user-instance is deleted, all other data specific for that user should be deleted as well --> in other words: SchoolYears, Courses, Teacher-Data, Subjects, Grade-Data (grades the user was in), Lessons, Replacement-Lessons, Exams, Marks, Supervisors, Room-Data, Homework, Homework-Media and also LessonTimes and BreakTimes, because it is possible that they only depend on the user or the users grade, so that they aren't reusable - neither for a user in the same school (but maybe for users in the same grade, but we don't care about this yet) ------> !!!! one big advantage of this practice is, that if a user is logged out or another user logs in, the application ensures that all school- or user-internal data is deleted (which is a very important argument for privacy! And: it simplifies the database-structure as well, because data that is downloaded from schools owned servers is only associated with that one specific user-entity in the CoreData-Database!)
this entity contains also all general data for a specific app user (name, email, username, serverID...)
this entity also has information that is necessary to have for building a complex timetable-structure, for modeling all features (e. g. Homeworks...) and for giving the best user experience (i. e. the grade, the courses, subjects, teachers, lessons, marks, exams and supervisors, Room-Data, break times, lessons times, homework, homework-media...)
email:					the email address of the user
firstName:				user's first name
lastName:				user's last name
lastConnectionDate:		the date of the last connection to the app-server from the user's school
loggedIn:				a boolean which indicates, if that user is logged in or logged out (the user should logout through the logout-button in the preferences-menu inside the application
loginDate:				the date, the user configured the app and logged in for the first time on a device
quizPoints:				the total amount of all points the user collected in quizzes
serverID:				the user's server-ID
username:				the username
sex: 					an integer value (see ISO/IEC 5218) determine which sex (male or female or maybe anything else -> see appropriate enum with raw value "Herr" or "Frau"
lastChange:			date when the user was changed last
appSetup: 				a boolean indicating if the setup for this app finished or if that specific user needs to login and setup his app
----- Relationships-----
currentSchoolYear:		the current school year, the user is in
quizBadges:			the badges the user reached in the quiz
school:				the school of the user
schoolsRooms:			the rooms for that school
schoolsSubjects: 		the subjects for that school
schoolsTeachers:		the teachers from that school
schoolYears:			the schoolYears, the application has saved for the user
schoolsCourseTypes: 	the course types for the courses that school has



Teacher (only saves the teachers which have courses in that specific grade for the user who tries to login and use the application)
abbreviation:			same as german "Kürzel" e.g.: "KN" for mister "Klein"
sex: 					an integer value (see ISO/IEC 5218) determine which sex (male or female or maybe anything else -> see appropriate enum with raw value "Herr" or "Frau"
email: 					email address from the teacher
firstName: 				self-explanatory
lastName: 				self-explanatory
serverID: 				unique autoincrement server ID for that teacher
titel: 					like "Dr." or "Prof."
writtenName: 			like how students normally speak to their teacher (e. g. "Schwester Angela")
lastChange: 			the date when this particular teacher was changed last (on server-side only -> this is no local update date)
----- Relationships-----
courses: 				all courses, the teacher teachs
owner: 				the relationship to the user, which uses the app (see the notes at the end of this documet!) --> teacher-data is data that is not only valid for one particular school year)
replacements:			all replacement lessons the teacher gives
supervisions:			all supervisions the teacher has during exams
Subject
abbreviation: 			the abbreviation for that subject (for example "D" for "Deutsch" or "E" for "English")
name:					the full name for that subject (for example:  "Englisch" or "Deutsch")
shortName: 			ist something like "Bio" for "Biologie"
color:					a color which is downloaded together with the subjects from the school's-owned-local-school-servers
complementaryColor 	a color which is a complementary color to the actual color for that subject
image					should contain binary image data if it is available - that binary image data is a image for that specific subject (also downloaded form the so called "local server" respectively the school's owned server
serverID:				also a unique autoincrement server-ID that the local school-server delivered into the app
lastChange: 			the date when this subject was changed on the server last
descriptionText:			a short text, which describes the subject
----- Relationships-----
course:				all courses that are for that subject available 
owner:					the user which "own" the subject in the databse (see the notes at the end of this documet!)
quizBridge:				used to assign quiz-data to specific subjects (for more please refer to the quizBridge-Documentation in this document below)
Delete-Rule: 			all courses are deleted as well, because a course only makes sense, if it has a subject
Room
capacity:				the capacity how many students fit into that room (not used in the current implementation)
floor: 					the floor where that room is located (not used in the current implementation)
use: 					the use of this room (for example for sport or physics)
beamer: 				a boolean which indicates if the room has a beamer
speaker: 				a boolean which indicates if this room has speaker
computer:				a boolean that indicates if this room has a computer
lastChange: 			the date when this room was changed last (only the data on the server side, this doesn't means any renovation of the particular room)
name:					the room of the name (usually the entire room-number – for example: "K302" or "Sporthalle" as well)
note:					a note concerning that room (Whatever you need it!)
serverID:				the unique server-ID of that room (which was specified by the local school-server)
----- Relationships-----
exams:					the exams which take place in that particular room
lessons:				all lessons which are taught in that room
owner:					the user who "owns" that room (see the notes at the end of this documet!)
replacements:			a reference to all replacement lessons which have that room as a result of a room-moving



SchoolYear
sense of the "SchoolYear"-entity: provide a entity which can be used for: 
1. detect whenever a new schoolYear has began, which means that new timetable data is necessary; 
2. building a wrapper around all that data which is specifically for one school year
start:					date when that particular school year begins
end:					date when that particular school year ends
isCurrent:				boolean that indicates if that schoolYear is the current schoolYear, where the user is in
name: 					the name of that school year (for example "2015/2016")
serverID:				unique server integer ID to identify this school year
lastChange:			the date when this schoolYear was changed last
----- Relationships-----
activeUser: 			a reference to a user, if that schoolYear is the current schoolYear (see isCurrent-Property) --> but the inverse property on the user entity simplifies assigning a schoolYear as a users current school year in code (so this is only for programmers convenience!)
breakTimes:			the times when the user has breaks in that schoolYear
lessonTimes:			the times when the user has lessons in that schoolYear
course:				all courses for that user's grade
grade: 				the grade in which the user goes
user:					the user whose schoolYear that is
----- Fetched Properties-----
selectedCourses:		fetches all course of that particular SchoolYear (all courses of the Courses-entity where the "selected" attribute is "true")


Grade
this entity represents a grade in that one user was at the time of one particular school year
name: 					a name of the grade like "Qualifikationsphase" or "Q2"
classSuffix: 			for lower classes: e. g. "a" in "5a"
serverID: 				an server unique auto-increment id for that grade (can be used to identify that grade on the server - for example when requesting replacement lessons)
gradeID:  				an integer, which determines, which level that grade is -> 1 for the first class 5 for the fifth and 12 for the twelfth class
lastChange:			the date when this grade was changed last – on server side!
	⁃	----- Relationships-----
one grade can have multiple schoolYears, because a user can repeat one grade in multiple school years because his marks are so bad....
schoolYear:			the schoolYears that the user was in for that one particular Grade (usually that must be one grade is associated with one schoolYear, but we also have to take care about the case if one student repeats a Grade)


Courses
they don't have a grade-relationship, because if a user repeats one grade, the courses would be taken into a new school year, because the grade is also taken in a new school year; vice versa: a grade has no courses because course a only associated with the appropriate school year they depending on (because every school year, the courses change)
it is that instance which provides the control over one complete course: it has related relationships to homework, lessons and exam for giving and it is kinda parent for many app-important entities which the users may often use
fullName:				the fullName of the course (for example something like "Mathematik Leistungskurs 2")
stringID:				a string ID which is used by "Untis", but which is only unique in one grade and one schoolYear
serverID:				that is a unique integer ID which uniquely identifies each course on the server (and respectively also in the application)
selected:				A boolean which indicates if that course was selected by the user for the course's schoolYear
writtenExam:			a boolean which indicates if that course was selected by the user to be written (have exams)
defaultWrittenExam: 		A boolean which indicates of the default value for this course is to write an exam. For example if the course is a "Leistungskurs", then you have to write exams. That value is usually defined by the server or rather on server-side
lastChange: 			the date when this course was changed last on server-side
----- Relationships-----
type:					the type of the course as an relationship to the courseType-entity (usually this is "GK" for "Grundkurs" or "LK" for Leistungskurs)
subject:				the related subject for that course (this relationship can be used really good to get a short description of the course: not "Biologie Leistungskurs 1" but "Biologie"; and to get an icon for that subject which perfectly can be useful for showing that subject-icon for a course because usually one user has each subject selected once)
exams:					all exams for that course in that particular schoolYear
homework:				all exercises/homework the user has created for that course
marks:					all marks for that course in that schoolYear (written [exams] and oral)
lessons:				an important relationship which contains all lessons for each course in one schoolYear
teacher:				the teacher who teaches the course
schoolYear:			the school year for which the course applies
Lesson
serverID: 				a unique server-ID which uniquely identifies each lesson on the server and in this application too
blockNumber: 			the number of the timetable-block (where that lesson is) -> from "Untis"
----- Relationships-----
lessonTime: 			the time (with date, day, timetable-rhythm, hour etc.); that relationship defines where this lesson takes place
replacementLessons:		all replacement-lessons for that particular lesson
course:				the course which is the owner for that lesson
room: 					the room where classes for that lesson will be given 
LessonTime
day: 					the day, when this lessonTime takes place
index:					the index for that lesson (means 0 for the first lesson, 1 for the second lesson and so on....)
start:					an integer value representing an NSTimeInterval to save the time when this lesson starts
end: 					an integer (which should save an NSTimeInterval) to represent the time when this lessons ends (-> see its counterpart  "start" as well)
timetableRhythm:		indicates, which is the current timetableRhythm (for more-week-timetables) --> !!!! TODO: the implementation of this is not really consistent through the app and there is maybe an external entity necessary
lastChange:			the last change date of this lesson time on server side
---- Relationships-----
lessons:				all lessons, that take place in that lessonTime (but for that one particular schoolYear only!)
replacementLessons:		all replacement-lessons, that take place in that lessonTime (but for that one particular schoolYear only!)
schoolYear:				the schoolYear for that this LessonTime is valid
BreakTime
this entity represents data that is used by the application to determine the times of the breaks
day:					the day when the break, represented by that one object, is
start:					the start time when that break begins
end:					the end time when that break ends
name:					the name for that break (like "Große Pause" or "Fünf-Minuten-Pause")
timetableRhythm: 		an integer, indicating in which timetable-rhythm that break applies
everyday:				a boolean value indicating if that particular break is everyday in the week (if the system requests the database for break times, then it searchs primarily for one break at one day, only when it found nothing, then it searches for everyday-break-times)
serverID:				a unique ID for this break time (given by the school-app-server) to identify each break-time uniquely (important if the name of a break changes)
lastChange: 			the date and time when this break time was changed last
----- Relationships-----
schoolYear:				the schoolYear for which that break applies
ReplacementLesson
date: 					the replacement lesson is at this particular day (more specifically the lesson which should be replaced normally took place at this date, but now it is replaced with a replacement lesson)
newLessonDate:			if the original lesson is moved to another date, this date specify the new date (but only the date: when at this date the lesson apply depends on the newLessonTime relationsip/attribute)
note:					a note for that particular replacement lesson which can contain additional information for that lesson or something like "Bitte gehe dir Material im Sekretariat holen")
serverID:				a unique ID for that replacement lesson on the server (and it should also be uniquely inside the application and one particular schoolYear)
type:					a integer, which is matched using an enum in code and which indicates, if that lesson is a free period, or if there is a supplyTeacher or a new room for that replacement lesson)
---- Relationships-----
newLessonTime: 		the new time when that lesson is (if it is moved, so it is maybe nil if the lesson wasn't moved)
newRoom:				the new room for that lesson - if there is a room replacement for that replacement lesson
referenceLesson:		the original lesson that is replaced with that replacementLesson (so it references the original lesson)
supplyTeacher: 			the teacher who is the supply teacher for that lesson (the teacher who appears instead of the regular teacher of a course)
CourseType
an entity representing one type of course (like "Grundkurs" or "Leistungskurs")
abbreviation:			the short for for that course type (for example: "GK" instead of "Grundkurs")
name:					the full name for that type of course (for example "Grundkurs")
serverID:				a unique ID returned from the school's owned local-school-server which uniquely identifies each courseType
lastChange: 			the date when this course types was changed last on the server
----- Relationships-----
courses:				all courses which are of that particular course type
owner: 				the owner for that course type (for more information refer to the notes at the end of this document!)
Homework
completionDate:			the date until that homework must be done
done:					a boolean value that indicates if the homework is done or not
notes:					a string that saves the user's note concerning that particular homework
task:					the actual homework or task that the user should do and that is represented by this "Homework"-entity
---- Relationships-----
media:					all media-files associated with that homework
course:				it represents for which course that homework is | it is a many-to-one relationship, because normally one course has multiple homework; in the case if there is a new school year and the user should get the opportunity to migrate his old courses homework to the new courses, then the homework can be migrated, if the application changes the course of all homework from the old course to the new course 
Media
a media file that only represents special/advanced media data for one particular homework
creationDate: 			the date when that media-file was added to a homework
data:					the binary data of the actual media-file (for example image data!)
[orderIndex:				an index that determines the order of all media files for one particular homework] --> now deprecated, because we will use an orderedSet as the relation from one Homework- to multiple Media-Objects
---- Relationships-----
homework: 				the homework whose part that media-file-object is
Mark:
the parent entity for a oral mark and a written mark -> it's only property is the "points"-property that indicates how many points the user's mark has
points:					points of that mark (usually in a range from [worst]1...15[best])
OralMark
child from "Mark" and used to represent a single oral mark
it doesn't need any points-attribute, because his parent ("Mark") already implements that
addedDate:				the date when that oral mark was added by the user (maybe useful for sorting)
quarter:				the quarter for that this oral mark is
WrittenMark
also a child or sub-entity from "Mark" and used to represent a single written mark of an exam --> logically his only relationship is that to one exam
addedDate:				date that indicates when that mark was added to the database (maybe useful for sorting or something similar)
---- Relationships-----
exam:					the exam which is evaluated by this writtenMark
Exam:
one exam for one course 
average:				the average course mark for that exam
date:					the date when the exam should be written
start:					the start time of that exam (saved as an integer)
end:					the end time of that exam (saved as an integer as well) 
name:					the name of the exam if it has one (like "Vorabiturklausur" or "1. Klausur")
note:					a note that the teacher created for that exam (like "Please, don't forget your formulary!")
indexInSchoolYear:		the index of that exam in the schoolYear (like 0 for the first exam, 1 for the second exam...)
---- Relationships-----
course:				the course that should write this particular exam
mark:					the written mark for that exam (if it has one)
room:					the room where this exam is written
supervisors:			an set of supervisors for that exam (--> is related to the supervisor-entity)
learnlist:				an associated learnlist for that exam which provides a quiz that the teacher created for supporting the learning process of his students
Supervisor:
represents one supervisor for a specific exam
start:					a time (saved as an integer) when that teacher who has the supervision about that exam should start his supervision
end					a time that is saved as an integer and that determines the end of the teacher's supervision
---- Relationships-----
exam:					the exam which is supervised
teacher:				the teacher which performs the supervision
WorkingGroups:
all working groups the application requested from the school's owned local-school-server, but just for the user's current grade
all working groups (that include "Projektkurse" and "AGs" are owned by the applications user, because he can select every time some working groups changed in what he or she is interested
archived: 				this property indicates, if it is a working group, for which the user was interested in the past or that is archived, because it is removed from the server or no more valid for the changed grade of the user -> but: it is also involved in the rating of web-articles and the user's interest, but not as high as it is for current selected working groups
keywords:				strings, separated by an comma, that are common short description-keywords of the course or working group so that they can be used by our algorithm to evaluate the importance of single web-articles
name: 					the name of the working group or project-course
selected: 				a boolean value indicating if the user selected that working group, so that he is interested in it
descriptionText:			a short description about that working group
serverID:				an unique ID from the server for one particular working group
type:					a type of one course as an integer (0 for "AG, 1 for "Projektkurs") -> matched in code using an appropriate enum
lastChange: 			the date when this particular working group was changed last on server-side

Quiz-area
QuizBadge
a badge that the user can achieve when answering quiz-questions
that entity is associated with the use, because one particular use has its own badges or levels inside a quiz
Delete-Rule: if the user of this badge is deleted, the badge is deleted too
points: 				the points that are necessary to reach that level/badge in the quiz
reached: 				a boolean value that indicates whether the user achieved that badge or not
---- Relationships-----
user:					the user which achieved that badge or not (also if a badge is not achieved by a particular user, the badge is also associated with that user, because it comes from the school's owned local-school-server and is data like subjects or room --> so it is associated with the user in any case)
QuizBridge
bridges a subject with a quiz and provides additional data for that subject associated with that quiz part -> that helps to separate the quiz data from the subject entity
Delete-Rule: if a quizBridge is deleted, then there is no more reason to keep the topics, learnlists and associated questions on disk, because user can only learn questions for their chosen subjects (which the user had chosen in the course-selection-process)
answeredQuestions:		holds the total amount of correct answered questions (due to performance reasons, that is saved static)
totalQuestions: 			holds the total amount of all questions associated with that quiz bridge (this is saved static as well -> due to performance)
---- Relationships-----
learnlists:				with that bridge respectively that subject associated learnlists
subject:				the subject which is bridged by that QuizBridge-Object
topics:					all topics associated with that QuizBridge/subject
Topic
one topic for questions in the CoreData-database, so it helps asking users question by bringing a structure into the questioning-process
completedPercent:		a percentage that indicates the percentage value of completed/correct answered questions
lastPlayedDate: 			the date where one question from that topic was played last
name:					the name of that topic
---- Relationships-----
bridge:					the related bridge, that bridges this topic to a subject
question:				all questions with that topic
Question:
that entity represents one single question which can be asked using a quiz. It can be contained in a learnlist and inside a topic (if it is contained in a learnlist, then usually it is also contained in a topic, but vice versa not every question of a topic must be inside any learnlist)
text: 					the entire question which should be asked from the application so that the user can answer it
explanation:				a short explanation text that the teachers added to explain the answer for the question
---- Relationships-----
answers:				all answer(-objects) for that question
learnlists:				all learnlists the question is part of
topic:					the topic of that question
Answer
That entity represents one single answer to a question. One question can have multiple answers (but they are unordered). So each answer-object contains advanced data for an answer (-> see the property-description of the answer-object below)
correct:				a boolean that indicates if that answer to a question is correct
text:					the answer text that is displayed in the UI in the appropriate buttons if the user request for playing one question
---- Relationships-----
question:				the only relationship of that Answer-entity to other entities is that question-relationship. It assigns every answer a single question, so that the system knows what answer belongs to which question!
Learnlist
fromCatalog: 			indicates that this learnlist was downloaded from a catalog
lastRefresh: 			indicates when that quiz was last updated
author: 				string name of the author ("Herr Klein" or "Frau Mustermann"....) --> no matter if it was a quiz downloaded from the global server or if it is only a local-server-quiz
percentStatus: 			the percentage of how far the learning progress is
name:					the name of that learnlist (like "Klausurvorbereitung 2. Halbjahr" or " Grundlagen Biologie")
---- Relationships-----
bridge:					the bridge which bridges the learnlist to a subject
exams:					all exams that uses this particular Learnlist for supporting the learning process for that exam (each exam can only have one learnlist!!!)
questions:				all questions that are in this learnlist (the learnlist-to-question-relationship's set is ordered, because usually the questions in one learnlist have a certain order!)


Description of how that database structure can be used to update timetable data 
(when a new school year begins as well as the timetable changed within a current school year)

The big advantage of a database structure like we did is that it supports easy update and delete-processes of timetable- and user-data. 
So when we would like delete user-data: It is simply enough to delete the main user-entity, every sensitive or private data which is only downloaded for that specific user from the school's owned local-school-server is deleted as well, because every other entities in that database schema are related to that user-entity (except for the School-entity) - so they're sub-entities of "User" and thanks to CoreData's great "Delete-Rules", Core-Data take care about everything concerning the deletion of that sensitive user data and all derived entities...
If we would like to update our user-data, because the timetable has changed due to the beginning of a new school year, we can benefit from a database schema like that we have too: In that case, we simply said do nothing else than archiving our current school year object. The application's user has a relationship to schoolYear that determines the current school year, the user is in ("currentSchoolYear"-relationship). When archiving the old schoolYear, after that we create a new schoolYear with all that necessary data to create a schoolYear (that is school year-data, grade-stuff, times for breaks and lessons, courses and their lessons). But the old schoolYear instance is still related to the user through the "schoolYears"-relationship on "User" – and that's expected behavior, because we archive old schoolYears! The Subject-, Room-, Teacher- and CourseType-Entities and their data is in that model completely independent from one particular schoolYear and is owned by the "User"-entity through the "owner"-relationship on all that entities -> that's also expected behavior. Why? Simply because that data is something general that only belongs to the User's school and it is associated with the user instead of the school, because it is private data delivered by the school's server only for registered students (we could have that data related to school-entity, but we don't do it, because this way CoreData take care about that already mentioned delete-stuff with its delete rules). That Subject-, Room-, Teacher- and CourseType-Data can be updated in a new schoolYear and their changes also have effects on old, now archived, data (which probably make sense, because if a room-name is changed, it doesn't matter in the archived timetable and doesn't destroy it). The only thing we shouldn't do is, deleting old subjects or teachers from our database (it's also possible, but it makes our old archived timetable not reusable if we may want that...). That way we have to larger-container-components which simplifies updating of data: We can update Subjects, Rooms, Teachers and CourseTypes independent of other stuff related to a schoolYears-timetable. That is pretty cool. The other way around we can only update the allocation of lessons inside a school year. That brings us to the next benefit of a model like that: We can update timetable data within a school year, simply by modifying that related "sub-entities/-components" from the SchoolYear-entity or rearrange lessons and courses. But the SchoolYear entity provides only an archive of timetable data for entire schoolYears, not for every timetable changes within each schoolYear. In other words: Each schoolYear-entity is the container around one timetable in one school year and is updated every time some timetable-data changed within a school year, so that it contains the current timetable-data for that school year (for archived school years that would be the timetable data at the end of that archived school year). That's important to understand, so that we can implement that correct in code. For example, if lesson times changed within a schoolYear, the application would take the user's current school year due to the "currentSchoolYear"-relationship on the "User"-entity, and that "currentSchoolYear"'s "lessonTimes" would be updated -> this has no effect on more general school-data like teacher-data! Also if entire courses changed within a schoolYear, it is possible to merge that courses together using a merging-process. SchoolYear is that entity which is a layer over timetable-data that often changes. That entity is very important and makes updates of data a lot easier. That entity is also necessary when trying to merge courses from one school year in the following -> for that reason we need to archive old "schoolYears"


YOU think, that you doesn't actually need that "SchoolYear"-entity as the parent for Courses, Grades, BreakTimes and LessonTimes, but...

there is one big reason why this makes sense! It is primarily for having a convenient user experience when browsing through old exams and marks. To have a history for marks, we need to bind them to a schoolYear, but as we designed our user interface, when clicking on details about a mark, we also have some details about that course (like name and color on the mark-detail-view-controller-scene...). Therefore we need to have these kind of history also for courses. But our user interface is designed in a way, that if we click on an exam inside the mark-detail-view, we have the opportunity to see details about that particular exam -> so we also have to save the exams and their related supervisors etc. That is such a whole bunch of objects we need for that history-capability. So it is much more easier to let them all be kinda child of one SchoolYear-entity. LessonTimes and BreakTimes are related to the "SchoolYear"-entity, because we assume that this can change through different schoolYears, so it is much easier to save that data associated with one school year – also because we need one SchoolYear-entity anyway for providing additional information about school years in a convenient way. The Grade-Entity also belongs to the SchoolYear, to track the grade the user was in for each schoolYear-object. The Subject-, Room-, Teacher- and CourseType-Entities belong to the User, because they're not connected really to some special schoolYear-Data that can be only valid for one schoolYear. That data can be reused in most of the cases in the following schoolYears. To have these four entities related to one schoolYear would also result in more complex database queries (for example when querying old quizzes for courses the user had in the past [that is by the way also one reason to have an archive with courses, so that past course-quizzes can be learned by the user]).
LessonTime and BreakTime are something like constants for one particular school year, because it is for example possible, that in the "Oberstufe" your breaks are longer than in the "Mittelstufe"! So all LessonTimes and BreakTimes are valid for exactly one schoolYear --> they are directly associated with one schoolYear! 
In a new school year, the whole initialization process starts again and the past schoolYears-Objects with all subentities (which include for example courses, homework and also -teachers- and -rooms- etc.) are also still saved in the database) That's maybe incredibly useful and one big advantage with a database design and one "SchoolYear"-entity which acts for many sub-entities like a parent-entity!



general annotation concerning delete rules:
	If a user is deleted, then every "sub-instances" should be deleted as well




other notes

Note: One SchoolYear-Instance and its sub-entities always represent the current time-table-data in that school year - there is no history of past timetables in one schoolYear! But: In a new school year, the application should create a new SchoolYear-Object with its own timetable --> so: every schoolYear has its own timetable, but only one timetable per schoolYear is saved, even if one schoolYear had multiple timetables, because the timetable changed within the schoolYear!

Note: You might ask yourself, why BreakTimes, LessonTimes and Grades are related to one schoolYear? One the other side, Subjects, Teachers and Rooms belong to the specific user! Why is that? Because one schoolYear is something like a parent or container for one timetable (and all timetable related data) in one school year. So one timetable in one schoolYear can have specific BreakTimes and LessonTimes, because they can be different in another schoolYear! Ok? But what about the Grade? You may think, that the grade belongs only to the user! Right, but the user has a relationship to a schoolYear and the Grade has a relationship to the schoolYear as well, so the schoolYear is also the container for the grade, because in one specific schoolYear, the user is in one specific grade and this way, we can track for every schoolYear, which Grade the user goes!!!! For more information concerning the Grade, read the Grade-Description above!
In contrast to that, Subjects, Teachers and Rooms are related to the specific User. You could think, that they are actually related to the school, but in our database scheme, the School-Entitiy only represents public school-Data and every user specific data (which is downloaded from the restricted school-server-area) is related to the User-entity. This is because of privacy and also when programming, it is much easier only let the private- or sensitive-data to hold a reference to the user-entity! Instead we could also bind that data to the school-entity, but we decided against that, to have one user-entity which is something like a wrapper around all private-school-data! Subject-, Teacher- or Room-Data aren't related to a schoolYear and with that to one timetable, because they represent data where it doesn't matter if that data changed. In other words: all teacher, subject or room data is static and can be the same across multiple timetables. It is much clearer if you think about following example: One teacher is at a school (for 3 years) and he had a couple of courses in the last 3 schoolYears. So he is something like a constant between all timetables in all schoolYears. It is possible that a teacher leaves the school, but then you can still leave him in the database, because no current timetable in a current schoolYear has related lessons to him (that must be done in Untis). It is also possible, that a teacher will change his name (for example because of marriage), then we simply can refresh that one teacher-object in the database and it doesn't matter if it is automatically also changed in past timetables/school years! Strictly speaking, we don't even need that relationship from that objects to the user, because the program should guarantee, that subjects are only there if a user is logged in, but with that relationship, we can take the advantage of CoreDatas delete-rules – which is pretty amazing!